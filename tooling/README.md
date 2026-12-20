# nftables-migration — reusable conversion tooling

Tooling proven in the edgehost FireHOL→nftables conversion (9 Dec 2026),
archived here for the mailhub/nathost/minivps conversions. Read
`../docs/firehol-to-nftables-playbook.md` first — it is the procedure;
these are the parts.

- `ipsets-to-nft` — atomic importer: update-ipsets output files
  (`.netset`/`.ipset`) → native nft interval sets. Single nft batch per
  set (flush+repopulate), keeps previous content on any failure,
  resolves the `ipip_country/` subdirectory layout. Install to
  `/usr/local/sbin/`.
  **PER-HOST ADAPTATION (do not edit the script)**: the target table
  defaults to edgehost's `inet firehol` — new conversions use neutral table
  names (minivps: `inet hostfw`). Override via `NFT_TABLE` env var in a
  drop-in for `nft-iplists-update.service` AND in the `iplists-import.conf`
  ExecStartPost context, e.g. drop-in containing:
  `[Service]` / `Environment=NFT_TABLE="inet hostfw"`. Set selection
  defaults to edgehost's 9 lists — override with `NFT_SETS="name1 name2 ..."`
  the same way (minivps analysis recommends evaluating `blocklist_de` —
  60-65% coverage of ssh attackers vs 13-18% for dshield/level1 alone;
  note `.ipset` single-IP files like blocklist_de are supported).
  If the host has no blacklist pipeline (like minivps), none of this is
  needed — do not invent one as part of the conversion.
- `nft-iplists-update.service` + `.timer` — hourly + OnBootSec=5min,
  Persistent; runs update-ipsets then ipsets-to-nft. Install to
  `/etc/systemd/system/`.
- `iplists-import.conf` — drop-in for nftables.service
  (`/etc/systemd/system/nftables.service.d/`): ExecStartPost repopulates
  sets at boot — closes the empty-blacklist window between table load
  and first timer run.
- `update-ipsets.conf` — reference config with `IPSETS_APPLY=0` (pure
  download/normalize pipeline, no kernel ipset writes). Adjust enabled
  lists per host — edgehost's selection lives in `/etc/firehol/` on edgehost.
- `edgehost-migration-report.md` — the post-conversion report from edgehost:
  final architecture, parity notes, rollback design, entry counts.

Dependencies on the target host: `firehol-tools` package (provides
update-ipsets — do NOT purge it when removing firehol), `nftables`,
`ulogd2` if NFLOG logging is replicated.
