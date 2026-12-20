# FireHOL → native nftables conversion playbook

**Accumulated operational experience from converting a real four-host fleet**
(edge host, mail hub, NAT/container host, minimal VPS — pseudonymized as
edgehost, mailhub, nathost, minivps) away from FireHOL/iptables-legacy to
native nftables. edgehost converted 9 Dec 2026 (reference implementation);
the remaining three 19–20 Dec 2026 — fleet complete, zero lockouts, zero
rollbacks fired.

This document is written as **living canon**: every conversion appended its
own section and dated gotchas. The dated, sourced, empirical entries are the
point — they are what later conversions actually consumed to avoid repeating
earlier tuition. Host pseudonyms are role-based because the lessons attach
to roles: the mail hub's tcp/25 carve-out problem exists on any mail hub,
not on one machine.

---

## 1. Why convert at all

- **Uniformity**: one firewall mental model fleet-wide. Today every host
  answer to "is this port open?" depends on which syntax the host runs.
- **Debuggability — the incident that triggered everything**: on 8-9 Dec
  2026 a full session was lost debugging container forwarding on edgehost.
  Packets were visibly accepted at every nft chain with correct oif, then
  vanished "impossibly" before postrouting. Root cause: they died one hook
  later in the **legacy xtables** FORWARD chain (policy DROP) — a plane
  invisible to `nft list ruleset` and never reported by nftrace. The
  firewall was effectively invisible to modern tooling. Standing lesson
  from that session: *"always inspect with iptables-legacy-save — the nft
  plane alone is blind here; that blindness cost a full session."*
- **FireHOL is stagnant** (3.1.8,Sept 2024-era packaging) and depends on
  the legacy xtables pipeline, which Debian will not support forever.
- **Honest counterpoint**: firehol works. If a host is frozen, rarely
  touched, and firehol has no operational problems there, conversion is
  optional. The real prize is uniformity + debuggability, not security
  (both enforce the same netfilter hooks).

## 2. The four-component distinction (prerequisite knowledge)

Do NOT confuse these — they are separate components, and the goal is to
eliminate only #1:

1. **FireHOL the firewall** — the config compiler + rule applier. THIS is
   what gets removed.
2. **iplists.firehol.org** — the IP-list aggregation website/project.
   Keep using its data.
3. **`update-ipsets`** — the download/parse/normalize pipeline tool
   (Debian package **firehol-tools**). MUST SURVIVE the conversion —
   it is the blacklist data plane and must never be purged with firehol.
   (Or replace it entirely — see `tooling/iplists/`: a dependency-free
   reimplementation of exactly the subset most fleets use, after which
   firehol-tools itself becomes purgable.)
4. **Linux kernel ipset subsystem** — the legacy in-kernel set mechanism.
   Only THIS integration is replaced, by native nft interval sets.

## 3. The key technical fact: two parallel netfilter pipelines

iptables-legacy (xtables) and nftables are **independent parallel
pipelines** in the kernel. Both hook the same packets; a packet must
survive BOTH. Neither plane can see the other:

- `nft list ruleset` shows nothing of the legacy plane.
- `iptables -S` on Debian 13 uses the nft alternative and shows nothing
  of the legacy plane either.
- ONLY `iptables-legacy-save` / `iptables-legacy -S` reveal FireHOL's
  actual rules.

**Verified live 19 Dec 2026**: on mailhub/nathost/minivps, `systemctl is-active
firehol` = active, `iptables -S` = empty, `nft` = no firehol chains —
yet `iptables-legacy -S` showed 392/141/194 real rules with DROP
policies. An inventory that skips the legacy plane will conclude
"firewall inert" and be dangerously wrong. (The near-miss happened while
writing this very document.)

Corollary: `systemctl is-active firehol` says nothing about rule
content — the unit is `Type=oneshot, RemainAfterExit=yes`; active merely
means the start command exited 0 at some point.

## 4. Pre-flight inventory (run everything, keep the output)

```bash
# identity + versions
firehol --version; cat /etc/os-release | head -2; uname -r

# the TWO planes — both, always
iptables-legacy-save  > legacy4.txt   # the real firehol ruleset
ip6tables-legacy-save > legacy6.txt
nft list ruleset      > nft.txt       # incus/lxc/f2b/partial nft tables

# ipsets (kernel) + their source files
ipset save > ipset-save.txt
ls -la /etc/firehol/ipsets/ /etc/firehol/ipsets/*/

# firehol config incl. custom services
cat /etc/firehol/firehol.conf /etc/default/firehol
ls /etc/firehol/services/   # drop-ins! (nathost has smtp-submission.conf)

# coexisting firewall-affecting software
systemctl list-units | grep -E 'fail2ban|incus|nftables|docker'
grep -r banaction /etc/fail2ban/jail.local /etc/fail2ban/jail.d/

# update pipeline health — DO NOT assume it works
ls -la /etc/firehol/ipsets/*.netset | head   # compare mtimes to today
cat /etc/firehol/update-ipsets.conf 2>/dev/null
systemctl list-timers | grep -i ipset
crontab -l 2>/dev/null | grep -i ipset

# other access paths (decides how brave you can be)
# - rescue console at the hoster? out-of-band? physical?
```

At-fleet facts already collected (19 Dec 2026) are in the per-host
appendices below — don't re-derive them, verify they're still current.

## 5. Design principles (proven on edgehost)

1. **Faithful translation, never redesign mid-conversion.** If a cleanup
   is tempting, note it for after the verification window. (edgehost's only
   deliberate deviations: dropped unused CONNMARK mangle machinery,
   collapsed duplicate accepts, added RFC 4890 link-local NDP to v6 input
   — all documented, none security-weakening.)
2. **The config manages ONLY its own tables** — never a global
   `flush ruleset`. incus, lxc, fail2ban own their tables; a global flush
   is boot-order russian roulette. (Real negative example: nathost's current
   `/etc/nftables.conf` starts with `flush ruleset` and coexists with the
   incus/f2b tables only by ordering luck.)
3. **`inet` family for shared v4/v6 filtering**; separate `ip` NAT table
   where v4-only semantics apply (masquerade).
4. **Blacklist enforcement preserved exactly**: INPUT src, FORWARD
   src+dst, OUTPUT dst; inbound DROP, outbound REJECT (tcp-reset /
   icmp-host-unreachable).
5. **Table naming**: edgehost kept the legacy name `inet firehol` for
   continuity — CONSEQUENCE: later agents repeatedly mistook it for
   legacy leftovers and the operator had to correct mid-session ("firehol
   on edgehost is legacy" / "we switched to nftables"). Recommendation for new
   conversions: name tables neutrally (`inet filter-host` or similar)
   and avoid the confusion entirely.
6. **Bridge classification is a conscious provisioning step.** FireHOL's
   FORWARD DROP policy meant every new incus bridge silently failed to
   egress until a `router` block was added. edgehost's nft design: trusted
   bridges (`TRUSTED_BRIDGES` set: lxcbr0, my-bridge) get full input;
   everything else falls into restricted `in_world`. Decide per host
   which bridges are trusted, and document that NEW bridges need a
   firewall decision at creation time.
7. **Atomic set updates**: single nft batch per set (flush+repopulate),
   keep previous data on any failure, never delete an active set before
   its replacement is ready.
8. **Truth = fresh upstream files, not kernel state.** At audit time
   edgehost's kernel ipsets were stale and didn't even match their own load
   files (firehol_level1: 58k entries in kernel vs 1.6k in file). Don't
   migrate kernel state — rebuild from files.

## 6. The proven conversion sequence (edgehost, 9 Dec 2026, ~1h)

1. **Build offline** in a workspace (`~/windsurf/edgehost-firewall/` — audit/,
   build/, migration-backup-*/). Write `/etc/nftables.conf` +
   `/etc/nftables/{00-defines,05-sets,10-filter,20-nat}.nft`.
2. **Install inert** — copy to `/etc`, nothing loads it yet.
   Validate: `nft -c -f /etc/nftables.conf` (rc=0).
3. **Reusable tooling** (now versioned in this repo under
   `nftables-migration/`):
   - `ipsets-to-nft` — atomic importer: `.netset`/`.ipset` files → nft
     interval sets; handles the `ipip_country/` SUBDIRECTORY layout
     (the country files do NOT live in the top-level ipsets dir —
     a flat importer silently misses them); keeps previous set content
     on any error.
   - `update-ipsets.conf` with `IPSETS_APPLY=0` — update-ipsets becomes
     pure download/normalize pipeline, never touches kernel ipsets.
   - `nft-iplists-update.{service,timer}` — hourly + OnBootSec=5min,
     Persistent; update-ipsets self-throttles per upstream frequencies.
   - `nftables.service.d/iplists-import.conf` — ExecStartPost repopulates
     sets immediately at boot. **Closes the empty-blacklist window**:
     sets defined in the config are empty at table-load time; without
     this drop-in the blacklist is silently open between table load and
     first timer run.
4. **Pre-test the riskiest pieces cheaply**: live-load one small set
   (abusive_vps, 10 entries) and one large one (firehol_level4, ~166k —
   watch memory on small hosts; edgehost peak was ~235MB for the full import).
5. **Arm the automatic rollback timer** (15 min) BEFORE cutover:
   oneshot unit that runs the rollback script unless cancelled.
6. **Cutover**: stop firehol, flush the legacy xtables plane
   (`iptables-legacy -F/-X` + `ipset destroy`), load nft config.
7. **Verify from a REMOTE host** — not from the existing session
   (established connections survive conntrack; a fresh ssh proves the
   real path). Then cancel the rollback timer.
8. **Verification matrix** (edgehost all-passed): remote ssh banner through
   public IP; container forwarding+NAT egress (http 200 from multiple
   containers); blacklist enforcement probe (pick an IP from
   firehol_level1, expect no response); logging pipeline (nft `log group 0`
   → NFLOG → ulogd2 → `/var/log/ulog/syslogemu.log` — NOT syslog);
   update pipeline end-to-end (timer-triggered, both stages exit 0).
9. **Persist**: enable nftables.service + timer, disable firehol.
10. **Retention window**: keep firehol/ipset packages + rollback script
    for a deliberate period (edgehost: 4 days), THEN purge consciously —
    the purge ends the rollback option implicitly; make it a decision,
    not a cleanup side-effect. When purging: `firehol`+`fireqos` go,
    **`firehol-tools` STAYS** (update-ipsets!).

## 7. Gotcha catalogue (dated, sourced)

- **8 Dec 2026** — legacy plane invisible to nft/nftrace; cost a full
  debugging session pre-conversion (motivating incident, §1).
- **9 Dec 2026** — kernel ipset state was stale/divergent from files;
  never migrate kernel state, rebuild from files.
- **9 Dec 2026** — the update pipeline had been **dead since ~June 2026**
  (6 months stale lists) — conversion didn't just preserve a security
  function, it RESTORED one. Always check update health in pre-flight;
  "preserve" may actually mean "repair".
- **9 Dec 2026** — country lists live in `ipsets/ipip_country/` subdir.
- **9 Dec 2026** — blocked countries on edgehost: vn/id/bd/uz, source ipip.net
  (`https://cdn.ipip.net/17mon/country.zip` via the firehol iplists
  mirror) — NOT the firehol iplists' own country datasets. Identify the
  ACTUAL source per host; don't assume.
- **9 Dec 2026** — legacy blacklist had NO whitelist exceptions
  (unconditional), so none were replicated. If LAN/mgmt immunity to
  false-positive blacklist hits is ever wanted, it's a documented
  addition to blacklist_src/dst — noted, not implemented.
- **10 Dec 2026** — post-conversion, adding apt-cacher-ng required an
  explicit new rule (`ip saddr 10.0.0.0/8 tcp dport 3142 accept` in
  in_world). The firewall is default-deny: every new service is a
  conscious rule. (Contrast on still-firehol nathost: no rule needed because
  `interface incusbr0 lan` had policy accept.)
- **13 Dec 2026** — purge done (firehol+fireqos; firehol-tools kept);
  reference configs archived in repo `etc/firehol/`. Rollback path ended
  here by deliberate decision.
- **13 Dec 2026** — agent confusion over the `inet firehol` table NAME
  (see §5.5) — two separate sessions had to be corrected.
- **19 Dec 2026** — is-active ≠ rules present; the inventory must check
  `iptables-legacy-save` explicitly (§3 near-miss).
- **19 Dec 2026** — firehol does not know `submission`/`submissions`
  service names — nathost needed `/etc/firehol/services/smtp-submission.conf`
  (`server_submission_ports="tcp/465,587"`). When converting nathost, this
  custom service must be translated too or container mail breaks silently.
- **19 Dec 2026** — nathost's `/etc/nftables.conf` begins with `flush
  ruleset` — a coexisting nftables.service is ALREADY enabled there.
  Conversion of nathost must reconcile/eliminate this, not add a third
  firewall actor.
- **20 Dec 2026 (nathost)** — iptables `--tcp-flags MASK COMP` translation:
  MASK and COMP are independent. firehol's malformed-packet protection
  uses TWO-FLAG masks for fin|syn / syn|rst / fin|rst
  (`--tcp-flags FIN,SYN FIN,SYN`) alongside full six-flag-mask variants.
  Translating everything as full-mask `tcp flags & (fin|syn|rst|psh|ack|urg)`
  is STRICTLY NARROWER (fin|syn|ack matches the 2-flag mask but not the
  full mask) = silently weakening protection. Read the exact mask column
  of every rule; nft preserves mask semantics natively
  (`tcp flags & (fin|syn) == (fin|syn)`).
- **20 Dec 2026 (nathost)** — incus hosts: incus installs its own nftables
  table accepting ALL forward to/from incusbr0 plus its own masquerade.
  While firehol runs, the legacy plane is what actually restricts
  container egress (parallel planes: both must accept). The moment legacy
  is flushed, incus's broad accepts become the only forward policy —
  silently WIDE OPEN. Any firehol router-chain egress matrix must be
  replicated in the new nft plane BEFORE the legacy flush, or the
  conversion widens the firewall it claims to preserve.
- **20 Dec 2026 (nathost)** — parallel-plane counter forensics: accept
  verdicts don't terminate cross-plane evaluation, so a packet counted
  on a legacy ACCEPT rule and on an nft DROP rule with IDENTICAL
  counters proves both planes saw it and the nft drop dominated —
  the legacy accept was dead code in practice. (nathost's :8443 src-
  exception: 7pkts/420B on both sides.) Use this to distinguish
  intent from actual behavior before translating exceptions.
- **20 Dec 2026 (nathost)** — dual-actor boot roulette, mechanistically:
  a coexisting nftables.service with `flush ruleset` can coexist with
  incus/fail2ban nft tables ONLY because nftables.service runs at
  network-pre — before incus/f2b create their tables at all. Any
  runtime `systemctl restart nftables` would wipe them silently.
  When inventorying a mixed host, check ordering assumptions, not
  just current state: correct-looking runtime state can be one
  restart away from destruction.
- **20 Dec 2026 (minivps)** — icmpv6 neighbor-discovery type accepts are
  LOAD-BEARING and must be unconditional (no ct state): conntrack never
  classifies multicast NS/NA as NEW, so state-dependent accepts miss them
  and v6 neighbor resolution silently dies (gateway → FAILED). Legacy
  firehol out_world6 had explicit unconditional icmpv6-type 135/136 accepts
  that were nearly lost in translation; caught within minutes because NFLOG
  logging was live. CHECK BOTH DIRECTIONS: input needs NS/NA/RS/RA (plus
  link-local fe80::/10 sourcing), output needs NS/NA unconditionally.
- **20 Dec 2026 (minivps)** — firehol rule-shadowing: `interface4 any` defined
  BEFORE a specific interface makes the specific one dead code — the `any`
  jump is unconditional and its chain ends in terminal DROP, so later
  interface jumps are never reached. minivps's "trusted" incusbr0 (server all
  accept) never actually operated; bridge input was world-policy in
  practice (verified empirically: nc probe to a non-listed port — timeout
  vs refused distinguishes dropped from accepted). LESSON: before
  translating "intent", verify the intent actually operated. Present the
  choice to the operator: restore intent (widening!) vs replicate actual
  behavior. minivps operator chose behavior-exact.
- **20 Dec 2026 (minivps)** — rehearsal technique validated: pre-loading the
  nft table WHILE legacy is still active is safe (both planes must accept;
  the stricter one dominates — the nft plane cannot widen anything) and
  shrinks the cutover gap to just the legacy flush. Verify no traffic class
  exists that legacy accepts but nft drops before doing this.
- **20 Dec 2026 (minivps)** — verification evidence beyond the operator's
  fresh-ssh test: fresh external UDP DNS queries in named's query log are
  per-packet proof of the input chain (UDP can't ride pre-existing
  connections); service access logs continuing post-cutover; NFLOG drop
  tails double as an anomaly detector — every deviation surfaces there
  within minutes. The sport-1024+ faithful translation was production-
  validated live: inbound tcp/443 from sport 883 correctly dropped.
- **20 Dec 2026 (minivps)** — hosts without blacklists/NAT shrink the design:
  no sets, no importer units, no nat table (incus masquerades in its own
  table; legacy firehol had no nat). The structure (defines/filter split,
  base chains, log tails) still applies. Also: v6-ONLINE hosts (unlike
  edgehost) make the NDP correction load-bearing rather than cosmetic.

- **20 Dec 2026 (edgehost)** — iplists hygiene: enablement is file-presence
  in `/etc/firehol/ipsets/` — every `.source` file means perpetual
  refreshes regardless of enforcement. edgehost carried 17 unused lists for
  years. When auditing a host's blacklist pipeline: (a) diff enabled
  vs enforced — they diverge silently; (b) check per-country `.source`
  mtimes: epoch dates (2000-01-01) are update-ipsets' disabled markers —
  ipip.net country data froze upstream ~Dec 2025 even though the CDN
  zip still serves, so country blocks may be cosmetic-history while
  appearing healthy; (c) CRITICAL, learned the hard way same day: the
  firehol levels are `merge` composites built LOCALLY from component
  lists — the components are never redundant no matter how completely
  the levels overlap them in coverage analysis. Disabling components
  freezes the levels ("ERROR no files available to merge", previous
  file content preserved = invisible staleness). Never judge pipeline
  health by file counts/mtimes; read the updater's merge output.
  Warnings about never-enabled optional components (bambenek_c2,
  malc0de, cleanmx_viruses...) are benign; a merge ERROR is not.
- **20 Dec 2026 (edgehost+minivps cross-host synthesis)** — attacker-profile-driven
  set selection. Two independent coverage analyses (banned-IP populations
  measured against list contents) show the optimal set is HOST-PROFILE-
  dependent, not uniform: minivps's attackers are ssh-bruteforce-dominated →
  blocklist.de alone covers 60% (it IS crowdsourced f2ban reports of that
  population); edgehost's are web-scanner/GCP-rotation-dominated → EVERYTHING
  tops out at 25.9%. CRITICAL COMPOSITION FACT: the firehol levels are
  parallel compositions, not nested supersets — level1 = dshield+feodo+
  spamhaus_drop, level2 = blocklist_de+dshield_1d+greensnow, level3 =
  bruteforceblocker+ciarmy+dshield_30d+myip, level4 = blocklist_net_ua+
  cybercrime+iblocklist×2. Enforcing level2 already enforces blocklist.de
  content — adding the standalone list then is pure redundancy (measured:
  zero incremental). For minimal-set hosts, standalone level1+blocklist_de
  is tighter (low-FP core + bruteforce churn, individual IPs aging out in
  ~48h) than importing a whole level. METHOD (reusable): extract banned
  IPs from fail2ban logs, interval-match against candidate list files,
  compute incremental coverage per list — script pattern in edgehost session
  history 20 Dec. Frequencies: blocklist.de upstream 15min, levels 1min,
  but the host's own hourly refresh is the real ceiling — tighten the
  timer before blaming upstream staleness. Before selecting sets for
  mailhub/nathost, RUN this measurement on their own ban populations first —
  mail-hub spam/bruteforce populations may differ from both.
- **20 Dec 2026 (mailhub)** — firehol inline-port services can be silently INERT:
  `server udp/10000:20000 accept` generated `-m helper --helper
  "/10000:20000"` — a conntrack-helper match that can never match anything.
  The INPUT intent never operated; only the DNAT+FORWARD path carried media.
  Audit technique: grep the legacy ruleset for `--helper \"/` — any hit is a
  dead service rule. Replicating it in nft is impossible/undesired; document
  as deviation, verify behavioral impact is nil (nothing listening).
- **20 Dec 2026 (mailhub)** — router-chain fall-through mechanics: firehol router
  subchains have NO terminal DROP — unmatched packets RETURN to the base
  FORWARD chain and continue into later dispatcher jumps. Counter proof:
  out_br_to_host and in_wan_to_videoconf carried IDENTICAL packet counts because
  every wan→incusbr0 packet traversed both (ESTABLISHED-only chain returned
  the NEW packets to the dispatcher). Shadowing analysis must account for
  this: a jump only shadows when the target chain terminates. minivps's case was
  terminal-DROP shadowing; mailhub's was accept-all fall-through — same method,
  different mechanics.
- **20 Dec 2026 (mailhub)** — the legacy flush MUST reset base-chain policies to
  ACCEPT: `iptables-legacy -F/-X` alone leaves policy DROP on empty chains,
  which blackholes everything even with a correct nft plane (both planes must
  accept). Correct cutover flush: -F/-X in filter+nat+mangle for both
  families PLUS `-P INPUT/FORWARD/OUTPUT ACCEPT`.
- **20 Dec 2026 (mailhub)** — rehearsal A/B debugging: when something looks broken
  during rehearsal, delete ONLY the nft tables and retest — if it is still
  broken it is pre-existing, not a deviation (proven with an ICMP oddity:
  echo beyond the a cloud provider gateway fails on legacy too — curl fine; never
  root-caused, pre-existing, irrelevant). Seconds to settle, zero risk since
  legacy never stopped.
- **20 Dec 2026 (mailhub)** — evidence-based cancellation executed as designed:
  operator unreachable for the fresh-ssh test, but production evidence was
  comprehensive — 409 external DNS queries (per-packet UDP), 10 external
  nginx hits, a REAL user IMAP login (993), full 587+465 submission pipeline
  with DKIM+LMTP delivery, zero NFLOG deviations in 23min. Port-22 input is
  structurally identical (same chain, same match shape) to four proven ports.
  Timer cancelled 5min before expiry; conversion stood. Addition to the
  evidence catalogue: on a mail hub, named's queries.log is the highest-rate
  per-packet input proof available (hundreds of external UDP queries/hour).
- **20 Dec 2026 (mailhub)** — corroboration layers for v6 service exposure:
  postfix `inet_protocols=ipv4` + absence of AAAA records + legacy v6 input
  all agreed, making replicate-exact the obvious operator decision. Check all
  three layers when framing that decision on remaining hosts.

- **20 Dec 2026 (mailhub, post-conversion blacklist deployment)** — stateless
  blacklist enforcement is incompatible with port exemptions: mailhub's mail-hub
  design (tcp/25 exempt both directions) was first implemented as stateless
  port matches and was empirically broken — return traffic carries ephemeral
  ports, so outbound mail to a blacklisted MX died on the returning SYN-ACK
  and inbound tcp/25 senders died when our SYN-ACK reply was rejected outbound
  (caught live: BLACKLIST-IN drop of `SPT=25 DPT=52194 RST`). Fix: `ct state
  != new return` at the top of both check chains — enforcement applies to
  connection-initiating packets only. No security loss: every attack
  connection's first packet is ct new. edgehost/minivps's stateless enforcement is
  correct only because they have NO exemptions; any future carve-out anywhere
  in the fleet needs the ct-new restriction. A/B test methodology: port 25 to
  a blacklisted host — before 5.0s timeout (return RST dropped), after 0.167s
  connection-refused (network roundtrip); port 443 stays 0.002s instant
  firewall reset throughout. Also: dead-upstream feeds discovered on fresh
  enablement — ransomware_rw (service discontinued), bambenek_c2 (HTTP/403),
  spamhaus_edrop (empty conversion). Enabling the full documented level
  composition on a new host will hit these; level merges build without them,
  coverage impact zero.
- **FireHOL FORWARD-DROP vs new incus bridges** — silent non-egress
  until a router block is added. In nft design this becomes the
  trusted-bridge classification; either way it's a provisioning-time
  decision. Document it in the host's AGENTS.md after conversion.

### 20 Dec 2026 (minivps blacklist layer, same-day post-conversion addition)
- **firehol_level1 is COMPOSITE**: `update-ipsets enable firehol_level1` alone
  downloads nothing usable — the list is merged locally from component lists
  and errors "no files available to merge". Must ALSO enable the components:
  dshield feodo fullbogons spamhaus_drop sslbl — but NOT spamhaus_edrop,
  ransomware_rw, bambenek_c2: those three are DEAD UPSTREAM (discontinued/
  403/empty — see the mailhub post-conversion entry below; they add only error
  noise, coverage impact zero). The components don't need their own nft
  sets — they only feed the level1 merge; NFT_SETS still lists just
  `firehol_level1`.
- **blocklist_de coverage validated in production**: within minutes of going
  live on minivps, real ssh bruteforce sources hit BLACKLIST-IN — the 60%/65%
  coverage figures from the auth.log correlation analysis hold against live
  traffic. Enforcement cost: memory peak 26.4MB for the level1+blocklist_de
  import (vs ~235MB for edgehost's 9-set full import) — trivial.
- **nft-table-env.conf pattern works as designed**: edgehost's ipsets-to-nft ran
  unmodified on minivps purely via the NFT_TABLE/NFT_SETS systemd drop-in
  overrides. Remember the env must ALSO be appended to the nftables.service.d
  import drop-in — the boot-path import needs the same table/sets targeting.
- timing note: operator approved applying the blacklist layer INSIDE the
  conversion observation window (day 0) as an additive change — enforcement
  only becomes real when sets populate, so the risk profile differs from
  rule changes. Pre-check critical IPs (operator, fleet, resolvers, key
  outbound destinations) against downloaded lists BEFORE the first import.

## 8. Per-host appendices

### edgehost — CONVERTED 9 Dec 2026 (reference implementation)

Full report: `nftables-migration/edgehost-migration-report.md` in this repo.
Debian 13, incus (raid1 project), 9 blacklist sets, ssh_rate meter,
scan protection. Post-conversion changes since: apt-cacher-ng rule
(10 Dec), package purge (13 Dec), config versioned in `etc/nftables*`.
Reboot-persistence chain (nftables.service + iplists-import drop-in +
timer) proven in production since the 13 Dec host reboot — enforcement
verified live 19 Dec: 17k+ `BLACKLIST-IN` entries in
`/var/log/ulog/syslogemu.log`, firing continuously (the chains use
NFLOG logging rather than counters — check ulog output, not `nft
counter` values).

### minivps — CONVERTED 20 Dec 2026

Inventory 19 Dec 2026: firehol ACTIVE (194 legacy rules, DROP policies),
nftables.service disabled, `/etc/nftables.conf` exists (content
unverified — read before writing anything). incus present (`inet incus`,
`bridge incus` tables). Minimal service exposure. No mail-hub role, no
videoconf. **Risk: LOW.** a cloud provider host — check rescue console availability
before starting. Note: firehol generates many rules from few config
lines — 194 legacy rules does not mean complex intent; read firehol.conf,
not the generated rules.

**Conversion outcome**: success, ~40min window incl. one in-window incident
(icmpv6 NDP output accepts missing — fixed live, see gotchas). Behavior-exact
translation per operator decision (shadowed trusted-bridge NOT restored).
Config: table `inet hostfw`, no nat table; migration notes in
the host's migration notes. Blacklist sets ADDED same-day
(operator-approved, see section-7 entry): firehol_level1+blocklist_de —
a coverage-validated selection NOT in edgehost's original 9-set design; evaluate
blocklist_de for every remaining host. Retention: firehol packages +
rollback script kept; purge scheduled per operator decision (~4-day window,
as edgehost).

### mailhub — CONVERTED 20 Dec 2026 (mail hub + videoconf NAT)

Inventory 19 Dec 2026: firehol ACTIVE (600 generated `-A` rules v4+v6 — the
appendix's original "392" was v4-ish counting; irrelevant since translation is
from the live capture), nftables disabled, incus with ONE container (videoconf),
legacy-generation `lxc` tables. NO blacklist pipeline (no ipsets dir, no
update-ipsets.conf, no kernel ipsets) — design shrank accordingly: no sets,
no importer, no timer.

**Conversion outcome**: success, zero deviations, ~45min end-to-end incl.
13min dual-plane rehearsal. Behavior-exact translation; operator decisions:
replicate-exact v6 (dns/http/https only), console available, GO immediate.
Config: table `inet hostfw` + `ip hostnat` (videoconf DNAT udp 10000-20000/3478,
tcp 5349 → 10.0.0.50); migration notes + evidence in the host repo.
Retained: firehol packages + rollback script pending purge decision.
Notables: the sport-1024+ faithful replication was production-validated AGAIN
(SPT=954→DPT=443 correctly dropped live during rehearsal); legacy
`server udp/10000:20000` INPUT was a never-matching helper rule (inert, not
replicated — media path is DNAT+FORWARD); evidence-based timer cancellation
performed per procedure with comprehensive production evidence.

### nathost — the tangled one (recommended order: 3rd, with most care)

Inventory 19 Dec 2026: firehol ACTIVE (141 legacy rules) **AND
nftables.service ACTIVE simultaneously** — two coexisting firewall
actors TODAY. `/etc/nftables.conf` starts with `flush ruleset` and
contains incus-API protection for :8443 (loopback/incusbr0 accept, rest
drop — that logic must be preserved into the converted config).
firehol side: `router incus-nat` block, smtp-submission service drop-in,
`interface incusbr0 lan` policy accept. Incus containers with NAT;
host memory tight (~3.5G available normally — the full blacklist import
peaked ~235MB on edgehost, fine, but watch concurrent load). **Risk: HIGH.**
Conversion must: merge the nft :8443 protections into the new config,
eliminate the flush-ruleset pattern entirely, translate the
smtp-submission drop-in semantics, and reconcile trusted/untrusted
bridge classification (incusbr0 only, or more?). This host most benefits
from the dead-man's-switch procedure.

**Conversion outcome 20 Dec 2026**: success, zero deviations, fleet
complete. Counter-verified inventory resolved every intent-vs-actual
question before translation: incusbr0 lan-policy genuinely operated
(7.4M packets — opposite of minivps), the :8443 src-exception was proven
dead code (identical-counters forensic above), smtp pinholes carry
production mail (16k+ packets). Translation caught one self-review bug
BEFORE loading: two-flag tcp masks (see gotcha above) — full-mask would
have weakened scan protection. Design: `inet hostfw` + `ip/ip6 hostnat`
(no blacklist machinery — no pipeline existed), R9-7 :8443 protection
absorbed, `destroy`-only-own-tables, flush-ruleset pattern eliminated.
Rehearsal 4min dual-plane: NFLOG live immediately, the only PASS-unknown
drops were the rehearsal's own negative probes (cross-verified against
legacy syslog history). Cutover evidence per procedure incl. edgehost
prometheus inbound + external DNS resolvers + container v6 egress +
hub→587/queue-flush. firehol disabled not purged; fireqos confirmed
inert 2017 stub. Config+notes in the host repo.

## 9. Conversion session checklist (copy into the host's session)

```
[ ] pre-flight inventory captured to a workspace dir
[ ] firehol.conf + services/ drop-ins read and understood line by line
[ ] update-ipsets pipeline health checked (stale? repair plan?)
[ ] rescue console / out-of-band access confirmed
[ ] rollback script written + rollback timer tested-once inert
[ ] nft config built offline, `nft -c -f` clean
[ ] REHEARSAL (since minivps, standard): pre-load the nft table while legacy
    is still active — both planes must accept so the stricter dominates;
    the nft plane cannot widen anything. Shrinks the cutover gap to just
    the legacy flush. Prerequisite: verify no traffic class exists that
    legacy accepts but nft drops (diff the accept matrices first),
    and keep NFLOG live during rehearsal — deviations surface in minutes
[ ] ipsets-to-nft + units installed, small-set + large-set pretest done
[ ] memory headroom checked for the large-set import
[ ] rollback timer ARMED
[ ] cutover: firehol stop, legacy flush, nft load
[ ] REMOTE fresh-connection verification (new ssh, not existing!)
[ ] container egress / NAT / service matrix verified
[ ] rollback timer cancelled
[ ] systemd enablement persisted
[ ] host AGENTS.md updated (edit/validate/activate workflow, trusted
    bridges, "new bridges need firewall decision")
[ ] repo copy of the host's nft config versioned
[ ] retention decision calendared (purge firehol after N days;
    firehol-tools STAYS)
[ ] this playbook appended with new experience
```

## 10. Source materials index

- `tooling/` in this repo: `ipsets-to-nft` importer, systemd units,
  `iplists-import.conf` drop-in, `update-ipsets.conf`, and the edgehost
  migration report — a complete worked example of the reference conversion.
- `tooling/iplists/`: the dependency-free replacement for update-ipsets
  itself (see its own README) — the endgame of component #3.
