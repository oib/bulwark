# ipsets / blacklist pipeline operations

Day-to-day handling of the blocklist data plane across the fleet.
Consolidated reference — lessons are in the playbook's gotcha catalogue
(dated), machinery docs in `tooling/README.md`, per-host state in the
host repos. THIS doc is how to operate it without re-learning anything.

*The per-host matrix below is the real state of the reference fleet at one
point in time — kept as a worked example of how differently-sized hosts end
up with different compositions, and of the documentation discipline. Role
pseudonyms as in the playbook.*

## Per-host pipeline status (worked example, as of 20 Dec 2026)

| host | sets enforced | exemptions | refresh | notes |
|---|---|---|---|---|
| edgehost | level1-4, abusive_vps, ipip_country vn/id/bd/uz (9) | none | hourly | partial level composition (missing fullbogons/malc0de/cleanmx_viruses — open operator decision (sslbl dead-in-practice, see below)); country sets FROZEN since 2025-12-16 upstream-abandoned |
| mailhub | level1+level2 (2) | tcp/25 BOTH directions, ct-new-only enforcement | 15min | full composition incl. fullbogons; mail-hub carve-out design documented per-host |
| minivps | level1+blocklist_de (2) | none, ct-new-only | hourly | full level1 composition |
| nathost | NONE | — | — | no pipeline existed pre-conversion; design correctly shrank |

Per-host state details belong in per-host inventory docs, not here.

## How the pipeline works (the mental model in one paragraph)

`update-ipsets` (firehol-tools package — NEVER purge it where a pipeline
exists) downloads/normalizes upstream feeds into files under
`/etc/firehol/ipsets/` on a systemd timer; `ipsets-to-nft` then atomically
imports the files into nft interval sets (single batch per set, keeps
previous content on failure). A drop-in on nftables.service repopulates
sets at boot — without it enforcement is silently open until the first
timer run. Enablement is FILE PRESENCE: any `.source` file in the dir
means the list refreshes forever. The firehol level lists are not
downloads — they are `merge` composites built LOCALLY from component
lists (see composition table below). Components are pipeline INPUTS:
never redundant no matter how fully a level overlaps them.

## Trust model (adopted 20 Dec 2026 — the operating principle)

**No feed is trusted because of its name, reputation, catalogue status or
availability. A feed earns trust through measured content quality,
demonstrated relevance and continuous validation.**

**Instructions age; pointers don't.** Canonical facts now evolve faster
than any single session's knowledge — within hours of the taxonomy
existing, a same-day instruction freezing feed statuses had become a live
trap (20 Dec: a deployment prompt hardcoded an enable-list that included
what became REJECTED-HOSTILE content). Documents must not freeze statuses,
compositions or verdicts; they point at `tooling/iplists/feeds.json` as
the authority evaluated at execution time.

Feed status taxonomy (in `tooling/iplists/feeds.json`): accepted /
experimental / rejected / unproven — every feed carries its evidence and
measurement date. Zero historical coverage is a fact about the past, not
proof about the future: `rejected` is for dead/hijacked upstreams;
measured-but-zero feeds are `experimental` under prospective observation,
never enforced.

### Coverage is three different measurements

1. **historical** — does the feed contain IPs that already attacked us
   (retrospective; the Dec coverage analyses)
2. **incremental** — does it add attackers the adopted feeds don't already
   cover (overlap-adjusted)
3. **prospective** — did it list the IP BEFORE the first attack on any fleet
   host — the actual purpose of a blocklist. Note the fleet-wide refinement:
   herd immunity counts — an IP listed after attacking mailhub but before
   reaching minivps still provided protection. Requires timestamped feed
   archives + f2b first-seen joins.

Shadow-mode observation infrastructure: experimental feeds download in the
parallel run, timestamped archives in `<base>/iplists-state/archive/<feed>/`,
never enter any level, never enforced. The analyzer (join archives against
f2b first-seen per IP fleet-wide) is future work — data collection started
20 Dec 2026 with bds_atif as the first subject.

## iplists-update — fleet-owned replacement pipeline (built 20 Dec 2026)

`tooling/iplists/` in this repo: a stdlib-python replacement for
update-ipsets, A/B-validated against the reference (exact match on 15/19
comparable outputs, residuals explained). Once deployed per the parallel-run
sequence in `tooling/iplists/README.md`, firehol-tools can be purged
everywhere and the purge guidance below becomes historical. Two upstream
feeds newly proven dead during the build: malc0de (service gone),
cleanmx_viruses (domain now serves casino spam — a feed-content hijack
the empty-guard correctly refused to import).

## firehol-tools is load-bearing — purge guidance (RESOLVED 20 Dec 2026)

`update-ipsets` — the download/normalize stage of every blacklist
pipeline — ships in the **firehol-tools** package. It is therefore
load-bearing on EVERY host with a pipeline: currently **edgehost, mailhub, minivps**
and must NEVER be purged there. Purging it does not fail loudly: the
timer errors, the last-merged files persist, enforcement keeps matching
fossilizing data while looking healthy — the exact invisible-staleness
failure this document exists to prevent.

Only **nathost** has no pipeline (verified twice 20 Dec) — there
firehol+fireqos+firehol-tools can all go at purge time. If nathost later
deploys a pipeline (a deployment prompt exists in `prompts/`), this
re-evaluates automatically.

NOTE this corrects a fleet assessment made in chat 20 Dec
("mailhub/nathost/minivps can drop firehol-tools") which reasoned from
conversion-time state and forgot the same-day blacklist deployments on
mailhub/minivps. Caught by nathost's session before the 24 Dec purge window —
exactly the right timing.

## Common operations

### Verify pipeline health (the ONLY correct method)
Run the updater and read its merge output — never judge by file mtimes
or entry counts (failed merges preserve previous files = invisible
fossilization):
```
/usr/sbin/update-ipsets -s 2>&1 | grep -iE 'error|merge'
```
- `WARNING: will be generated without X` for never-enabled optional
  components = benign noise
- `ERROR: no files available to merge` = BROKEN — a component went
  missing; the level is now frozen
Then confirm the importer side: run `ipsets-to-nft` and expect
"loaded atomically" per set, no ERROR lines.

### Add a list
1. `update-ipsets enable <name>` — or on older versions place/refresh
   its `.source` in the base dir; verify a `.netset`/`.ipset` appears.
2. Add the nft set definition to `05-sets.nft` (or host equivalent) and
   the match rule to the blacklist check chains.
3. Add the name to the importer's set list — on modern deployments via
   `NFT_SETS` env in a drop-in (see tooling/README), on edgehost edit
   `/usr/local/sbin/ipsets-to-nft` SETS array.
4. Validate: updater merge output clean, importer loads it, nft set has
   elements, NFLOG shows expected behavior.
5. Update the host repo inventory doc + the matrix above.

### Remove a list
FIRST check it is not a component of any enforced merge composite —
`grep -A15 'merge <levelname>' /usr/sbin/update-ipsets` shows the
components. If it IS a component: stop — removing it freezes the level
(the Dec-20 incident: all four levels frozen for hours because
"redundant" components were disabled; coverage overlap proved
embedding, not redundancy). If genuinely unreferenced: move its
`.source`+data files out of the dir (keep them — reversal is trivial),
remove the nft rules + set, remove from importer list, document.

### Change refresh cadence
Edit the timer's OnUnitActiveSec. Facts: upstream publishes fast
(levels 1min, blocklist.de 15min) — local refresh is the only ceiling
that matters. edgehost/minivps hourly, mailhub 15min (mail hub, bruteforce churn).
Hourly is sufficient in general because fail2ban is the reactive
backstop for anything the list misses in-window (operator ruling
20 Dec 2026).

## Level composition reference (merge inputs, from update-ipsets source)

- level1: bambenek_c2† dshield feodo fullbogons spamhaus_drop
  spamhaus_edrop† sslbl ransomware_rw†
- level2: blocklist_de dshield_1d greensnow
- level3: bruteforceblocker ciarmy dshield_30d malc0de myip
- level4: blocklist_net_ua cybercrime cleanmx_viruses iblocklist_spyware
  iblocklist_webexploit
- († = dead upstream, verified 20 Dec: ransomware_rw discontinued,
  bambenek_c2 HTTP/403, spamhaus_edrop empty; feodo stale since 2026-03)
- sslbl is DEAD-IN-PRACTICE: downloads fine but upstream has been empty
  since 30 Jun 2026 (file timestamps identical on mailhub+minivps, fleet audit
  20 Dec) — contributes zero entries. Not worth enabling anywhere;
  edgehost's open composition decision thereby reduces to fullbogons +
  malc0de/cleanmx_viruses as the only live-value additions.

KEY structural facts: levels are parallel compositions, NOT nested
supersets. level2 embeds blocklist.de — adding it standalone is pure
redundancy on any host enforcing level2. Levels merge locally even with
missing components, silently producing smaller-than-documented lists.

## Known frozen/dead data (do not mistake for health)

- ipip.net country sets: frozen at 2025-12-16 everywhere — upstream
  abandoned by the iplists project though the CDN zip still serves.
  edgehost enforces them as cosmetic history (operator decision pending:
  drop/repoint/accept). mailhub/minivps correctly did not adopt them.
- abusive_vps: no `.source` exists — static 10 entries by absence.

## Coverage measurement method (before changing any host's selection)

Extract ban population: `grep -oE 'Ban [0-9.]+' /var/log/fail2ban.log* |
sort -u`; interval-match against candidate list files (netset/ipset are
CIDR-per-line or `add <set> <cidr>` formats); compute per-list hits and
greedy incremental coverage. Reference populations measured 20 Dec 2026:
edgehost web-scanner-heavy caps ~26% total; mailhub bruteforce+web mixed 46.6%
for level1+level2; minivps ssh-dominated 60% blocklist.de alone. The value
of a blacklist layer is attacker-profile-dependent — measure, don't
assume.
