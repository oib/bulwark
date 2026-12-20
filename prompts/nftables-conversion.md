# nftables conversion prompts

Agent-session prompts for converting a host from FireHOL/iptables-legacy
to native nftables, distilled from four real conversions (zero lockouts,
zero rollbacks fired). Usage: paste the MASTER prompt into the host's
agent session, then append a per-host block you write for the host being
converted (template at the bottom). Recommended order for a fleet:
lowest-risk host first (builds experience), most tangled last.
Do not run two conversions concurrently.

Prerequisites: git access to this repo on the host, a host ops repo or
equivalent documentation destination, and — for remote-hosted machines —
confirmed rescue-console availability BEFORE scheduling cutover.

---

## MASTER PROMPT (paste first)

````
You are converting THIS host from FireHOL/iptables-legacy to native
nftables. This is a security-critical infrastructure migration following
a proven fleet procedure — correctness and behavior preservation take
priority over speed and simplification. The reference conversion (edgehost,
9 Dec 2026) succeeded with this exact procedure.

## Step 0 — Read the canon before touching anything

git clone https://github.com/oib/bulwark.git ~/repos/bulwark 2>/dev/null || git -C ~/repos/bulwark pull
(credentials are already in ~/.git-credentials)

Read COMPLETELY, in this order:
1. ~/repos/bulwark/docs/firehol-to-nftables-playbook.md — procedure, gotcha
   catalogue, and the per-host appendix for THIS host
2. ~/repos/bulwark/tooling/README.md + the tooling files there
3. ~/repos/bulwark/docs/mental-model.md — the thinking layer

The playbook's gotcha catalogue is hard-won operational truth — several
entries cost full sessions. Do not skip it.

## Step 1 — Pre-flight inventory (capture everything to ~/fw-migration/)

Run the full inventory block from playbook section 4, especially:
- iptables-legacy-save / ip6tables-legacy-save — the REAL firehol rules.
  NEVER conclude anything from `iptables -S` or `nft list ruleset`
  alone: legacy xtables and nft are parallel pipelines invisible to
  each other (this blindness once cost a full debugging session).
- /etc/firehol/firehol.conf + /etc/firehol/services/ drop-ins — read
  every line; these are the INTENT you must preserve
- blacklist pipeline: does this host use ipsets/update-ipsets at all?
  (check for ipset4/blacklist4 in firehol.conf, /etc/firehol/ipsets/,
  update-ipsets.conf). If yes: check freshness of the list files —
  "preserve" may actually mean "repair" (edgehost's pipeline had been dead
  6 months when audited). If no: the nft design simply omits blacklist
  sets — note it as a host difference, don't invent them.
- SHADOWING CHECK (minivps lesson): verify the firehol.conf intent ACTUALLY
  OPERATED before translating it. If the generated dispatcher jumps all
  traffic into a catch-all chain before specific-interface jumps, and the
  catch-all ends in terminal DROP, the specific chains are dead code.
  Probe empirically: nc from a container/host side to a non-listed port —
  timeout means dropped (world policy governs), refused means accepted
  (trusted path live). Where intent and behavior diverge, present BOTH
  options to the operator before cutover — restoring intent is a widening
  and is THEIR call, not yours.
- IPv6 reality check: is this host v6-online (global unicast address)?
  If yes, icmpv6 NDP correctness is LOAD-BEARING, not cosmetic: conntrack
  never classifies multicast neighbor discovery as NEW, so state-dependent
  accepts miss it and v6 neighbor resolution silently dies. Legacy firehol
  carries unconditional icmpv6 type 135/136 accepts — find them in the
  legacy ruleset (input AND output — check both directions) and replicate
  them unconditionally. Post-cutover verification must include `ip -6
  neigh` reaching REACHABLE for the gateway plus an outbound ping6.
- what coexists: incus/lxc tables, fail2ban (banaction?), docker,
  any existing /etc/nftables.conf content + whether nftables.service
  is enabled
- out-of-band access: confirm with the operator whether a rescue
  console exists for this host BEFORE scheduling cutover. If none,
  the dead-man's switch is the only safety net — say so explicitly.

Verify the playbook's per-host appendix facts are still current — they
were captured 19 Dec 2026. Report any drift.

## Step 2 — Design + build offline

- Faithful translation, never redesign mid-conversion. Note cleanup
  temptations for the post-verification window.
- Name the table NEUTRALLY (e.g. `inet filter` is taken by nftables
  default — use `inet hostfw` or similar). Do NOT reuse the name
  `firehol` — on edgehost that choice caused repeated later confusion.
- The config manages ONLY its own tables. NEVER `flush ruleset`.
  incus/lxc/fail2ban own theirs.
- if this host has no blacklists, the design shrinks accordingly —
  the structure (defines/sets/filter/nat split) still applies.
- Build in a workspace, install inert, validate `nft -c -f`.

## Step 3 — Tooling + rehearsal

- If blacklists exist: install ipsets-to-nft, the systemd units, and
  the iplists-import drop-in from ~/repos/bulwark/tooling/
  (adapt per host via the NFT_TABLE/NFT_SETS env vars documented in
  nftables-migration/README.md — systemd drop-in Environment= lines,
  do NOT edit the script). firehol-tools package must be
  installed/kept — it provides update-ipsets. Pre-test smallest and
  largest set imports; check memory headroom (~250MB peak for edgehost's
  full import — this host may have less).
- Write the rollback script BEFORE cutover: restore firehol
  (systemctl start firehol — it rebuilds from firehol.conf), remove
  the nft enforcement tables, disable what you enabled.
- Test the rollback script SYNTAX and logic inert (bash -n, walk
  through it) — you will not get a second chance to test it live.
- PRE-LOAD REHEARSAL (validated on minivps): after validating `nft -c -f`,
  load the table for real WHILE legacy is still active — both planes must
  accept a packet, so the stricter plane dominates and the nft plane
  cannot widen anything. First confirm no traffic class exists that
  legacy accepts but nft drops (compare chain logic carefully; icmpv6
  invalid-state edge cases are negligible). Leaving it loaded shrinks
  the cutover gap to just the legacy flush and proves atomicity.

## Step 4 — Cutover (only with operator present/aware)

1. Confirm with the operator before starting the cutover window. Batch
   ALL operator decisions into ONE consolidated pre-cutover brief:
   rescue-console availability, trust-classification/behavior-vs-intent
   decisions found during inventory, go/no-go. Respect their time.
2. Arm the dead-man's switch: a systemd timer 15min out that runs the
   rollback script. Show the operator the cancel command in advance.
3. Cutover: stop firehol, flush the legacy plane
   (iptables-legacy -F/-X, ipset destroy if used), load the nft config.
4. Verify IMMEDIATELY, in order:
   a. your existing session still responds (necessary, not sufficient)
   b. a FRESH ssh connection from off-host (established connections
      survive via conntrack — only a new connection proves the path)
   c. service matrix: the host's actual public services
   d. container egress/forwarding if applicable
   e. v6 neighbor resolution if v6-online: ip -6 neigh REACHABLE + ping6
   f. NFLOG drop tails as anomaly detector: every deviation surfaces in
      /var/log/ulog/syslogemu.log within minutes — scan it actively
      during the whole window (this is how minivps's icmpv6 incident was
      caught in under 2 minutes)
   Independent evidence that can substitute/augment operator tests:
   fresh external UDP queries in service logs (per-packet proof — UDP
   can't ride conntrack), access-log continuity, correct drops of
   unsolicited traffic proving the negative path live.
5. Only then cancel the rollback timer. If anything fails and isn't
   fixed within the window — LET THE TIMER FIRE, that's what it's for.
   Evidence-based cancellation is legitimate when fresh-path proof is
   comprehensive even if the operator is temporarily unreachable; if in
   any doubt, re-arm once (+15min, tell the operator) rather than cancel.

## Step 5 — Persist + document

- enable nftables.service (+ timer/drop-in if blacklists), disable
  firehol. Do NOT purge firehol packages in this session — the purge
  ends the rollback option and is a separate deliberate operator
  decision some days later. When it happens: firehol+fireqos go,
  firehol-tools STAYS.
- version the host's nft config: push to the host's repo
  (OWNER/nsX, creds already present) under etc/nftables*/ with a
  migration-notes file: what existed, what was translated, deviations.
- update the host repo README with the operational essentials:
  edit → `nft -c -f` → `nft -f` workflow; which bridges/interfaces
  are trusted; "new bridges/services need a firewall decision".
- APPEND to the playbook (~/repos/bulwark, push): new gotchas, deviations
  from the edgehost experience, anything that surprised you — the playbook
  is the fleet's living memory. Update the host's appendix status.
- final report: inventory diffs, verification evidence, rollback
  retention state, open items.

## Hard constraints

- Do not weaken existing security policies; do not silently drop rules.
- Do not reboot.
- No destructive firewall change outside the armed-rollback window.
- If the inventory reveals the firewall was ALREADY broken/inert before
  you started — stop and report rather than "fixing" it silently:
  that's a security finding the operator must decide on.
````

---

## PER-HOST BLOCK TEMPLATE (write one per host, append after master)

A good host block is short and contains exactly what the master prompt
cannot know. The pattern that worked across four conversions:

````
This host is <role> — <one-line risk assessment>: firehol <active state,
rule count, policy posture>, nftables.service <state>, incus/docker
<present/absent — which tables exist>, service exposure <one line>,
special roles <none or what>. Host-specific hazards found in preflight:
<IPs/artifacts worth knowing>. <Rescue-console type> — confirm
availability with the operator in step 1.
````

Real examples of what belonged in blocks (pseudonymized):
- "194 legacy rules ≠ complex intent — firehol generates many rules per
  config line; read firehol.conf, not the generated rules" (minivps)
- "/etc/nftables.conf exists on this host — read it before writing
  anything; if it's leftover boilerplate, say what it contains" (minivps
  found boilerplate; nathost found a live flush-ruleset anti-pattern)
- "mail hub: postscreen already enforces RBLs at the SMTP layer — the
  blacklist design must exempt tcp/25 with ct-state awareness or inbound
  mail silently blackholes" (mailhub)
- "container NAT host: enumerate ALL containers and their egress needs —
  the egress verification matrix is long; the smtp/submission pinholes
  carry production traffic" (nathost)

## Operator notes

- The prompts assume the session can ssh the host as root directly or
  runs on it, with git credentials available.
- Sequence them days apart, not hours: the retention/observation window
  of one conversion informs the next.
- After each conversion, the operator decision pending is the firehol
  package purge — the prompts deliberately exclude it.
- If a host runs a coexisting flush-ruleset nftables.conf, its conversion
  additionally ends that boot-ordering roulette — arguably the biggest
  security-consistency win of all.
