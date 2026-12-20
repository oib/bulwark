# bulwark

Operational canon for Linux firewall engineering with nftables — distilled
from the conversion of a real four-host fleet away from FireHOL/iptables-legacy
(zero lockouts, zero rollbacks fired), and from running the resulting
blacklist pipelines in production.

This is not a firewall. It is the knowledge layer for operating firewalls
well: a mental model that survives contact with reality, a conversion
playbook with a dated gotcha catalogue, and production tooling for
threat-intelligence blocklist pipelines — including a dependency-free
replacement for FireHOL's `update-ipsets`.

## What's here

- **`docs/mental-model.md`** — how to *think*: parallel netfilter planes,
  conntrack semantics, intent-vs-actual verification, layered enforcement.
  The failure mode this addresses is modeling failure — when the packet's
  actual path diverges from the imagined one.
- **`docs/firehol-to-nftables-playbook.md`** — the conversion procedure and
  its dated, sourced gotcha catalogue. The entries are empirical: each one
  cost something, and later conversions consumed them to avoid paying again.
- **`docs/ipsets-operations.md`** — operating the blacklist pipeline:
  health verification (run output, never file state), the trust model
  (no feed is trusted because of its name or catalogue status — it earns
  trust through measured content quality), and the three-coverage
  measurement framework (historical / incremental / prospective).
- **`tooling/iplists/`** — `iplists-update`: a Python3-stdlib-only
  replacement for `update-ipsets` (no firehol-tools, no iprange, no pip).
  Atomic writes, empty/shrink/expansion guards, If-Modified-Since
  politeness, retention derivatives, per-run JSON health status.
  A/B-validated against the reference implementation. Plus `ab-compare`,
  the semantic comparison harness.
- **`tooling/`** — the nft importer and systemd units bridging downloaded
  lists into native nft interval sets.
- **`prompts/`** — agent-session prompts for conversions and blacklist
  deployments: the procedure encoded as instructions, with per-host-block
  templates. Useful even without agents as checklists.
- **`skills/`** — the operational discipline compressed into an AI-agent
  skill (behavioral layer pointing at this repo, not duplicating it).

## The operating principles

- **Never conclude anything from one plane.** iptables-legacy and nftables
  are parallel pipelines, invisible to each other.
- **Verify run health, never file state.** A frozen pipeline's files
  persist while looking healthy.
- **No feed is trusted because of its name, reputation, catalogue status
  or availability.** Feeds earn trust through measured content quality,
  demonstrated relevance, continuous validation. Dead and *hijacked*
  upstreams exist — we found a feed's domain serving casino spam.
- **Negative tests are half the verification.** Egress working ≠ egress
  correct. Proving what is blocked is as important as proving what passes.
- **Instructions age; pointers don't.** Documents point at machine-readable
  authority evaluated at execution time rather than freezing statuses.

## License

MIT — see LICENSE.
