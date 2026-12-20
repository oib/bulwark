# The fleet firewall mental model

Conceptual foundations every agent needs before touching any firewall in
this fleet. Distilled from the firehol→nftables conversion project
(Dec 2026) — each idea here cost real debugging time. For procedures see
the playbook; for the traps in detail see its gotcha catalogue. This doc
is the *thinking*; the playbook is the *doing*.

## 1. Two parallel netfilter pipelines — the foundational fact

iptables-legacy (xtables) and nftables are independent parallel pipelines
in the kernel. Both hook the same packets. **A packet must survive BOTH**
— an accept in one plane does not rescue a packet dropped in the other.

Neither plane can see the other:
- `nft list ruleset` — blind to legacy
- `iptables -S` (nft backend, the Debian default) — blind to legacy
- nftrace — blind to legacy
- ONLY `iptables-legacy-save` / `iptables-legacy -S` reveals legacy rules

Consequences:
- "No rules visible" means nothing until BOTH planes are checked. An
  inventory that skips the legacy plane can conclude "firewall inert"
  while 400 rules with DROP policies are live. (Near-miss, 19 Dec 2026.)
- Packets can vanish "impossibly": accepted at every nft chain with
  correct metadata, then dropped one hook later in the legacy pipeline.
  This cost a full debugging session pre-conversion (8 Dec 2026) and is
  the reason the fleet converted at all.
- Parallel planes make forensic tricks possible: identical counters on a
  legacy ACCEPT and an nft DROP prove the packet traversed both and the
  drop dominated — the accept was dead code in practice.

## 2. Enforcement is connection-oriented even when rules look packet-oriented

- conntrack never classifies multicast traffic (icmpv6 NDP!) as NEW.
  State-dependent accepts silently miss it. ND/NDP accepts must be
  unconditional — both directions.
- Stateless port exemptions are directionally broken: return traffic
  carries ephemeral ports. Any carve-out requires ct-state awareness
  (`ct state != new return` before enforcement chains). Attack surface
  is unaffected: every attack connection's first packet is ct new.
- `iptables --tcp-flags MASK COMP`: MASK and COMP are independent.
  Two-flag masks (fin|syn) are not full-mask masks. Translating loosely
  silently weakens scan protection. Read the exact mask column of
  generated rules, not the config's intent.

## 3. Intent vs actual — configs lie

- A firewall config documents INTENT. What matters is what OPERATES.
  firehol's generated dispatchers can shadow later rules entirely
  (unconditional jumps into terminal chains = dead code after them;
  conversely router chains fall through because they lack terminal DROP).
  Ordering in the config file is not sufficient evidence either way.
- Verification is empirical: counters on the generated chains, or probe
  traffic that distinguishes outcomes. Never translate an "intent" you
  haven't proven operates — you may be faithfully replicating dead code
  or widening something that was never open.
- Services may be inert in non-obvious ways: firehol inline-port syntax
  generated never-matching conntrack-helper rules. Audit:
  `grep --helper \"/` on the legacy ruleset.

## 4. Layered enforcement points — firewalls are not the only reputation layer

- Reputation enforcement belongs at the layer that can reject
  gracefully. Mail: postscreen/RBLs at the SMTP layer (sender gets an
  actionable error) rather than silent firewall drops on tcp/25.
  Blocklists at the firewall protect everything else.
- fail2ban and blocklists are complementary, not redundant: lists catch
  known-bad infrastructure preemptively; f2b handles the uncapturable
  long tail (rotating cloud IPs, one-off probes). Coverage analyses on
  this fleet: web-scanner populations cap at ~26% list-capture,
  ssh-bruteforce populations reach 43-60% — the value of a blacklist
  layer is attacker-profile-dependent per host.
- Container platforms install their own netfilter logic: incus creates
  nft tables accepting ALL bridge forwarding. On a mixed host the host
  firewall may be the ONLY thing restricting container egress — remove
  it without replication and you silently widen, not weaken.

## 5. Update pipelines are production systems, not config

- Data planes (blocklist imports) fail silently: a failed merge
  preserves the previous file, so content looks healthy while fossilizing.
  Judge pipeline health by RUN output (merge errors, exit codes), never
  by file mtimes or entry counts.
- Composite lists (firehol levels) are built LOCALLY by merging component
  lists — components are pipeline inputs, never redundant, no matter how
  completely the composite overlaps them in any coverage snapshot.
- Boot-time gaps: sets defined in config are empty at table load. Without
  an import-on-boot mechanism, enforcement is silently open until the
  first scheduled update.
- `systemctl is-active` on oneshot/RemainAfterExit units says nothing
  about what the unit's rules actually contain.

## 6. Change discipline — the methods that made zero-lockout conversions possible

- Rehearsal: load new nft rules while legacy is still active. Both
  planes must accept, so the stricter dominates — you cannot widen.
  Cutover gap shrinks to the legacy flush.
- A/B debugging during rehearsal: remove only the new plane and retest —
  distinguishes pre-existing breakage from your deviations in seconds.
- NFLOG-first: firewall logging (via ulogd, NOT syslog) is a verification
  instrument. Every deviation surfaces within minutes. Tail it during
  any change window.
- Remote cutovers: dead-man's switch (timer-triggered rollback) armed
  BEFORE the change; cancel only on evidence — fresh connections or
  multiple independent per-packet proofs across protocols. UDP query
  logs are per-packet proof (can't ride conntrack); established sessions
  prove nothing.
- Verification means negative tests too: proving what is BLOCKED matters
  as much as what passes. Egress working can mean correct or wide-open.
