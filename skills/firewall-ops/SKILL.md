---
name: firewall-ops
description: Operational discipline for nftables firewall work — inventorying, debugging, or changing firewall rules on any host, or when packets vanish mysteriously. Encodes the parallel-plane mental model and verification discipline that cost multiple debugging sessions to learn. Written for agent sessions but the discipline is agent-neutral.
---

# Firewall operations discipline

Canon lives in the bulwark repo: `docs/mental-model.md` (thinking),
`docs/firehol-to-nftables-playbook.md` (procedures + dated gotcha
catalogue), `docs/ipsets-operations.md` (blacklist pipeline operations),
`tooling/` (importer, units, iplists-update). Clone it before non-trivial
work — and note that everything in this skill is a compressed pointer:
the skill carries behavior, the repo carries knowledge. Update the repo;
the skill only compresses what is stable.

## Non-negotiable inventory discipline

1. **Never conclude anything from one plane.** iptables-legacy and
   nftables are parallel netfilter pipelines, invisible to each other;
   a packet must survive BOTH. `iptables-legacy-save` is the only legacy
   truth; `nft list ruleset` is the only nft truth. Even on converted
   hosts, legacy artifacts can reappear (rollback scripts restore them).
2. **`systemctl is-active` ≠ rules present** for oneshot firewall units.
   Inspect rule content, not unit state.
3. **Coexisting tables belong to their owners** — incus, fail2ban,
   docker manage their own. Never `flush ruleset`; never edit a table
   you don't own; host configs manage only their own tables.
4. **Incus accepts all bridge forwarding in its own table** — the host
   firewall is the only egress restriction for incus containers. Any
   change to forwarding must account for this.

## Editing workflow

Edit the config files → validate (`nft -c -f`) → activate (`nft -f`).
Then update the versioned copy wherever the host versions its configs.
Default-deny means new services need explicit rules; new bridges need a
conscious trust classification, not a default.

## Debugging vanished packets

1. Tail the NFLOG destination first — firewall logging does NOT go to
   syslog. Know where the host's ulog writes before you need it.
2. Check both planes; add temporary counter rules to bisect hook points.
3. Suspect conntrack classes: multicast (NDP) is never ct NEW;
   exemptions need ct-state awareness — stateless port exemptions break
   on return traffic, which carries ephemeral ports.
4. A/B: remove only the suspect layer and retest — distinguishes
   pre-existing breakage from your change in seconds.
5. Intent vs actual: verify what OPERATED with counters/probes before
   blaming or replicating a rule — shadowing can make config dead code.

## Blacklist pipeline

- Canonical chain: feed download → files → importer → nft interval sets.
  Judge pipeline health by merge/run output, NEVER file state — a frozen
  file persists while looking healthy.
- Levels are LOCAL merges of component lists — components are pipeline
  inputs, never redundant. Disabling one freezes its level invisibly.
- Selecting lists: measure first — extract the ban population,
  coverage-test against candidates. Dead/hijacked feeds exist upstream;
  check content, not catalogue.
- Full reference: `docs/ipsets-operations.md` in the repo, including the
  trust model (accepted/experimental/rejected/unproven) and the
  three-coverage measurement framework.

## Before any risky change

- Remote hosts: dead-man's-switch rollback timer armed before cutover,
  cancelled only on evidence (fresh connection or multiple per-packet
  proofs). Established sessions prove nothing — conntrack rides them.
- Negative tests are mandatory: proving what is blocked is half the
  verification. Egress working ≠ egress correct.
- When in doubt, let the timer fire. That is what it is for.
