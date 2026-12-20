# blacklist-deployment — post-conversion blacklist layer prompt

Agent-session prompt for adding the ipset/nft blacklist layer to a host
AFTER its firewall conversion, distilled from two real deployments.
Usage: paste the master prompt, append a per-host block written for the
target host (guidance at the bottom). The core discipline: measure the
host's actual attacker population against candidate lists BEFORE selecting
— coverage percentages from one host do not transfer to another.

---

## MASTER PROMPT

You are deploying a blacklist (iplists) enforcement layer on this host —
a post-conversion addition to an already-native-nftables host. The machinery
and lessons are fully proven twice in this fleet; your job is measurement,
correct host adaptation, and verification — not invention.

### Step 0 — read the canon first

git clone https://github.com/oib/bulwark.git ~/repos/bulwark 2>/dev/null || git -C ~/repos/bulwark pull

Read, in this order:
1. `docs/firehol-to-nftables-playbook.md` section 7 — specifically the
   **20 Dec 2026 (minivps blacklist layer)** entry (composite levels need their
   components enabled, env-var adaptation pattern, pre-check critical IPs)
   and the **20 Dec 2026 (mailhub)** entry (stateless enforcement is incompatible
   with port exemptions — ct-new-only is load-bearing; dead-upstream feeds
   catalogue)
2. `tooling/README.md` + the machinery files there
3. the host repo's own conversion notes (the host's own ops repo) for table names and
   architecture facts
4. reference implementations if useful: the mail-hub reference implementation is
   most complete design document (ct-new rationale, carve-out semantics,
   verification anchors)

### Step 1 — measure before deciding

- Capture the fail2ban ban-rate baseline FIRST (per day + per jail, all
  rotated logs) — this is both the before/after fitness measurement AND
  input to set selection. Save it before touching anything.
- Extract the host's attacker population: unique banned IPs from
  fail2ban.log* plus repeat auth.log offenders.
- Download candidate lists to a SCRATCH dir (no enablement yet) and
  correlate: coverage % per set, per combination. The decision table the
  operator expects: level1 alone, level2 alone, level1+level2, +level3,
  +level4 — with what marginal coverage each level buys and what FP class
  it costs. Precedents: minivps ssh-population blocklist_de 60%; mailhub
  all-jail population level2 43%, level1+level2 46.6%, +l3 52.1%, +l4 61.1%.
- Establish mail reality (decides the tcp/25 question — see host block):
  does anything LISTEN on tcp/25 inbound (host postfix? forwarded container
  port?) and does the host or its containers send direct outbound-25
  (SPF-authorised webapp senders, non-relayed)?
- Pre-check critical IPs against the downloaded lists BEFORE any import:
  operator admin IPs, fleet IPs, upstream resolvers, key outbound
  destinations. A blacklist that blocks the operator is a self-inflicted
  incident.

### Step 2 — one consolidated operator brief

Present: coverage table with recommendation, tcp/25 carve-out shape given
the measured mail reality (full enforcement / outbound-only exemption /
both-directions exemption), timer frequency (fleet default hourly;
mailhub runs 15min because bruteforce rotation — justify if you want it),
memory cost projection. One GO decision. Note level4's FP class: cheap-VPS
noise — on any host that accepts inbound mail or serves users on cheap
hosting/VPNs it is usually the wrong trade; on pure web hosts it may be fine.

### Step 3 — deploy (additive, empty-sets-first)

1. firehol-tools must be installed (update-ipsets). `/etc/firehol/update-ipsets.conf`
   with IPSETS_APPLY=0 from `tooling/`.
2. Enable the level composites AND ALL their components — levels are merged
   LOCALLY; a level without components silently freezes or never builds.
   Dead upstream, never enable: ransomware_rw, bambenek_c2, spamhaus_edrop.
   Verify component entry counts after first fetch — "downloads fine" is not
   "live" (sslbl carried ZERO entries on mailhub, feodo one; disable empty ones).
3. Install `tooling/ipsets-to-nft` → /usr/local/sbin/; units →
   /etc/systemd/system/. NFT_TABLE + NFT_SETS env overrides in BOTH the
   nft-iplists-update.service drop-in AND the nftables.service.d
   iplists-import.conf drop-in (minivps lesson: boot path needs the same env).
4. Add the sets (empty) + enforcement chains to the host config. Use mailhub's
   chain design as reference:
   - ct state != new return FIRST in both check chains — LOAD-BEARING, not
     optional: without it any exemption is dead (return traffic carries
     ephemeral ports) and even without exemptions it is the correct shape
   - NFLOG-unlimited terminal chains, verification via logs never counters
   - WAN-scoped, v4-only, input/forward src DROP + output/forward dst REJECT
5. `nft -c -f` → `nft -f` — with empty sets enforcement is inert. Then fetch
   + first import: enforcement activates exactly then, observably.

### Step 4 — verify

- A/B enforcement proof: tcp/443 to a blacklisted member = instant reset
  (~0.002s); same host non-blacklisted port or exempted port = network
  behavior (roundtrip-time RST or timeout); non-blacklisted control =
  normal. If exemptions exist: prove return traffic passes (the mailhub A/B:
  5.0s timeout broken vs 0.167s refused working).
- NFLOG BLACKLIST-IN accumulation within minutes — the internet provides
  the test traffic.
- Production continuity: the host's real services, container egress,
  outbound mail banner test if outbound-25 exists.
- Memory before/after the import.
- Watch the FIRST timer run for run health: merge warnings are failures
  even when files look fine (edgehost first-hygiene-pass lesson).

### Step 5 — persist + document

- Host repo: config, units, drop-ins, baseline file, a blacklist-notes.md
  with the measured coverage table and the operator's decisions.
- Host AGENTS.md: operational essentials — ct-new is load-bearing, never
  delete component .source files (levels freeze), NFLOG-not-counters.
- Append to the playbook gotcha catalogue — every deployment so far
  surfaced one new lesson; yours will too.
- Report: coverage measured vs chosen, verification evidence, memory cost,
  before/after measurement plan (7–14 days).

### Hard constraints

- Blacklists are additive narrowing — but a false positive on a mail path
  is silent data loss, the worst failure mode. When in doubt, exempt and
  measure rather than enforce and hope.
- Never enable level4 without explicit operator sign-off on its FP class.
- Never invent enforcement for ipv6 — the fleet design is v4-only by
  deliberate simplicity.

---

## WRITING THE HOST BLOCK — what belongs in it

The host block carries what measurement cannot. Real examples of what
mattered (pseudonymized), as a checklist:

- **table names and config layout** from the host's conversion notes
- **memory posture**: measured import peaks are small (~20-30MB kernel for
  level1+level2-scale deployments) — a non-issue for sane selections, but
  measure on constrained hosts anyway
- **tcp/25 analysis both directions, independently**: does anything public
  listen inbound (check master.cf + container pinholes — don't assume)?
  Does the host send outbound-25 directly (SPF-authorised direct-send is
  the sharp case — correlate mail.log relay destinations against scratch
  lists for the FP predictor)?
- **container population**: FORWARD carries real user traffic both ways —
  enforcement design must include container egress verification
- **attacker population profile**: mail-heavy and web-heavy hosts produce
  different coverage distributions across jails — never reuse another
  host's percentages, measure
