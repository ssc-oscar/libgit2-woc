# Targeted / one-off grabs — add specific commits (and their trees) to gen between version cuts

> **Status (2026-12-03): clone0 half CONFIRMED.** The fetch tooling/host policy, worklist format, da8
> landing, scale, the blob-content backfill path, and the map-update semantics below are clone0-
> sanctioned — this answers isaac's `coord/isaac/ASK-clone0-oneoff-gen-golive.md`. The **live-gen fold
> itself (phase 3) is da5's**: da5 owns `convgen` serialization with the live append writer (single
> writer / per-sec lock — see Invariants). clone0 hands da5 the da8 dump; da5's driver folds. The
> reader side is established.

How to pull a **known set of commits** into the WoC object store **now**, without waiting for the
next version cut and without `clone --mirror`-ing whole repos. This generalizes the **CVE tree
backfill** (`cveTreeExtract.sh`, see `coord/clone0/ASK-da5-cve-git-tree-backfill.md`), which already
runs this way continuously. Use it for: missing merged-PR/landed commits, agent-tier commits that need
file rows, CVE-flagged commits, any "we're missing these N commits (and their trees for diffs)" ask.

## Pick the right path first

| You need | Path | Weight |
|----------|------|--------|
| Commit **records only** (author/committer/msg/parents/tree-sha; no file diffs) | **RT lane** → da4 RT store + `c2r.edges`. No gen fold. | light, hourly |
| Specific **commits + their trees** (for file-level diffs / SZZ), SHAs known | **targeted fetch-by-sha → convgen into the collecting gen** (THIS doc) | light, on demand |
| Whole **projects never in WoC**, full history | enqueue to `gather_new/V2608_regrab_queue.txt` → `clone --mirror` at the batch/gen cut (`PIPELINE.md`); or bootstrap via `ls-remote` tips + fetch-by-sha below | heavy |

Key fact that makes the light path possible: **git fetch resolves a commit SHA directly**
(`reachable-SHA-in-want`), so `git fetch <repo> <sha>` works even when the commit is not a ref tip —
no clone needed. (Only *tree*-oid wants fail; fetch by *commit* then read its tree.) Trees come along;
`--filter=blob:none` skips blob content (backfill blobs separately only if you need file *content*,
not just changed *paths*).

## Where it runs — da hosts, NOT clone0
clone0 is the IO-bound RT-catchup/fetch tier; do not add targeted-fetch load there. **Every da host
(da3/da4/da5/da8) has GitHub egress + a token** and SSD. Fetch on a da host, fold on da5 (owns
base∪gen), land olists on da8. This keeps clone0's cap for the live stream.

## Procedure (4 phases)

**1. Worklist (isaac or clone0).** Produce `<commit-sha40>\t<woc-repo>` for the target commits, drop
those already in the store (BF/`hasObj` dedup), bound by the request. `mkCveWorklist.sh` is the
reference (joins a flagged set ∩ `c2r.edges`). For a WoC-mangled project key, the GitHub URL is
`https://github.com/<owner>/<repo>` — owner/repo split is the **first `_`** (GitHub owners contain no
`_`); the path is case-insensitive so the lowercased mangled form fetches fine. Ship the compact
worklist to the da fetch host.

**2. Targeted fetch (da host).** `cveTreeExtract.sh` (token-authenticated via `http.extraHeader`,
token off-URL; `GH_TOKENS_FILE` pool, one PAT/line = 5000/hr each): per repo
`git fetch --filter=blob:none --depth=2 <repo> <shas>` → enumerate commit+tree → olist
(`repo;type;sha`). Dedup vs WoC (`cleanBlb|hasObj` / `hasObjBF`). Resumable (`.done`/`.dead` per repo).
Olists → `da8:/mnt/ordos/data/data/update/RT/<tag>/` (tag = the request, e.g. `cve_trees`,
`aidev_landed`). Blobs deferred — add a phase-2 blob backfill (`fetchNew.py --want-file`, no haves) only
if file *content* is needed, mirroring the two-phase deferred-blob path in `PIPELINE.md` /
cve44 stage-6 blob-fold.

**3. Fold into gen (da5) — the frequent add-to-gen.** `convgen`/`convgen_after.sh` folds the da8 olist
dump into the **current collecting generation** (today `commit_gen3` / `tree_gen3` under
`/fast/All.blobsGen/`; blob gen on da8), appending verbatim LZF slices + building `.sidx`+`.bf` per
touched sec. This is the *same* convgen the version grab uses, just run **on demand / continuously**
rather than once per cut — the gen is append-only while "collecting," so targeted commits simply join
the in-progress version and fold into the frozen set when it cuts.

**4. Downstream pickup (isaac).** Once objects are in the gen, the reader (`cmputeDiffGenFB`,
sidx-first: gen `.sidx` → base) sees them: run the incremental `c2dat` (records), `c2fbb` tree-diff
(file rows), and `c2P`/`c2r` project mapping over the new commits. A prior diff that logged these as
misses (`WOC_FBLOG`) now resolves on re-run. Deliverable = batch ∪ RT ∪ targeted.

## Which maps update — by object type added
The gen fold adds **content**; it does **not** by itself create any commit→project edge. Project
membership rides `c2r.edges` (isaac folds → `c2P-RT`, unioned shard-wise with batch `c2PFull`), NOT the
gen. So what a one-off updates depends entirely on `--types`:

| type added | gen (content) | b2f (blob→file) | c2P (commit→project) | c2dat / c2fbb |
|------------|---------------|-----------------|----------------------|----------------|
| **blob**   | blob gen      | **yes** — path carried in `blob.idx` | **none** (no project edge) | supplies file *content* for existing c2fbb rows; adds no rows |
| **tree**   | tree gen      | —               | **none**             | enables tree-diff → c2fbb file rows for commits already present |
| **commit** | commit gen    | —               | **yes — but only via `c2r`**, not the gen fold | c2dat records + c2fbb (needs the trees too) |

**New projects appear only on the commit path, and only through `c2r`.** A commit one-off MUST emit
`c2r` (`commit;repo`, the same seam clone0 produces for the RT lane) — folding the commit object into the
gen does **not** map it. isaac folds those edges into `c2P-RT`, deforking repo→canonical project via
`p2P`; a **brand-new project** (no `p2P` fork-family yet) gets **identity-defork** (repo = its own root,
isaac ask #7) and is re-attached to its true fork-root at the next full cut (V2608) when forks are
recomputed. A **blob/tree-only** one-off (e.g. CVE#44) adds **no projects** and needs no c2P action.

## rtOnDemand — the parametrized operational lane (operated by clone0)
`rtOnDemand` is the thin, reusable front-door that runs the procedure above as a single parametrized
one-off. **clone0 operates it** (orchestration/dispatch); it **reimplements nothing** — it stages
parameters into the existing `classify`/`grabGitI` → drain → `convgen` path and enforces the invariants
below so a one-off can't skip them.

**Parameters**
- `--repos <list>` — the repo set (WoC-mangled keys or URLs), `;`-sep gz.
- `--types blob[,tree,commit,tag]` — which object types to grab.
- `--source reuse|fetch` — reuse existing clones vs fetch fresh.
- `--want <oids>` (opt) — explicit OID want-list for a targeted set (else enumerate-all).
- `--filter blob:none|tree:0|none` (fetch mode) — partial-clone filter.
- `--ver V2605` — the collecting gen to append to; `--tag <name>` — da8 landing (`update/RT/<tag>`).

**Where the work runs** (resolves the clone0-vs-da question): clone0 *drives* the lane either way, but
places the heavy fetch per `--source`:
- `--source fetch` → fetch on a **da host** (da3/4/5) via `cveTreeExtract.sh` (token pool) — keep
  clone0's Ceph cap for the live RT stream. clone0 dispatches and tracks.
- `--source reuse` → run `grabGitI` **where the clones already are** (CVE#44: on clone0, already
  fetched — no new egress). This is the only case the grab itself runs on clone0.

**Flow:** stage params → (fetch on da host if `fetch`) → olist `repo;type;sha;path` (`;`-sep gz), sorted
by dir → `grabGitI` (CWD = clones root; dir field = `<shard>/<repo>`) → `New<ver>.<tag>.<type>.{idx,bin}`
→ drain `da8:update/RT/<tag>` → **hand da5 the fold** (`convgen` into the collecting gen) → **if
`--types` includes commit, also emit `c2r` for isaac's `c2P-RT` fold**.

**Instance #1 — CVE#44 blob backfill:** `--repos cve_trees_hiconf --types blob --source reuse
--ver V2605 --tag cve_blobs`. Reuses the ~91.5k existing clones; `grabGitI` over the 9.85M-row sharded
olist; drain to da8; da5 blob-gen fold. Content only → **no c2P change**, feeds **b2f** via the paths in
`blob.idx`.

**clone0's answers to the ASK's four questions:** (1) fetch = `cveTreeExtract.sh` on a **da host** for
fresh; `grabGitI` where the clones live for reuse. (2) worklist = `sha40;repo` **`;`-sep gz** (NOT tab —
WoC convention); the blob-backfill olist = `repo;type;sha;path`. (3) land at `da8:…/update/RT/<tag>` and
**ping da5 per batch** — the fold is da5-serialized (single `convgen` writer), not auto-pickup. (4) 1.37M
commit-tree fetches are fine on the da-host path; shard by repo, resumable (`.done`/`.dead`), throttle to
the per-PAT 5000/hr token budget.

**Scaling note — by-sha fetch MUST chunk per repo.** `cveTreeExtract` puts all of a repo's shas on one
`git fetch origin $shas` line and feeds whole `by_repo` lines to `xargs -I{}`. For a repo with many
worklist shas this overflows **twice**: the fetch arg line past ARG_MAX (~50k shas), and — worse —
`xargs -I{}` "argument line too long" (~3k shas) which **aborts the entire xargs batch**, silently
skipping every remaining repo (symptom: `done+dead << repos`). For any worklist where a repo can carry
thousands of shas (re-diff sets, commit-bombs — e.g. AIDev `hyperspaceai_agi` = 1.2M shas = 88% of one
list), the rtOnDemand runner must **chunk** each repo's shas (`split -l 2000-4000`, fetch each chunk
`--depth=2 --filter=blob:none` into one accumulating bare repo) and **dispatch repo NAMES only** to xargs
(worker reads shas from a per-repo file). Route giant repos through the same chunked by-sha path, NOT a
full clone — `reachable-SHA-in-want` fetches non-tip worklist commits a `heads+tags` clone would miss.

## Invariants / cautions
- **Append to the CURRENT collecting gen only.** Never fold into the frozen base or a frozen gen
  (offsets above would shift). `LAYERED_STORE.md` is authoritative on the gen lifecycle.
- **Dedup is exact at convgen** (`.sidx`/`.idx` lookup), not the grab BF — a stale BF only risks a
  re-fetch, never a store duplicate or a dropped object (binary-fuse: 0 false negatives).
- **Serialize convgen with the live append writer** (single ingest writer / per-sec lock). Feed the
  targeted batch through the same convgen queue/driver; don't hand-run a parallel convgen into gen
  dirs an append driver is writing.
- **Idempotent / resumable** — re-running re-dedups (hasObj + convgen), so interrupted runs just
  resume; safe to re-issue the whole worklist.
- **Blob:none by default** keeps it cheap and is sufficient for changed-path file rows; blob content is
  a separate opt-in backfill.
- Run the fetch on a **da host**, never clone0.

## Tooling
`mkCveWorklist.sh` (worklist), `cveTreeExtract.sh` (da-host fetch, token pool) — both on
`ssc-oscar/gather_new`. `convgen` / `convgen_after.sh` / `sidx` / `build_bf` — `ssc-oscar/libgit2-woc`
`woc/` (deployed in `~/bin` on da5). Reader: `cmputeDiffGenFB` with `LAYERED=` gen fallback +
`WOC_FBLOG=<miss file>`.

## Worked example — AIDev decision_quality (2026-12)
- **Missing commits in existing WoC projects** (the fetchable landed commits, and agent-tier commits
  needing file rows): pure phase-1→4 targeted grab — fetch those SHAs' commits+trees on da5 →
  `update/RT/aidev_landed` → convgen into gen3 → isaac re-diffs (`file_changes_recovered`).
- **Never-in-WoC projects** (1,115, `aidev_needs_retrieval.lst`): enqueued to the V2608 regrab queue for
  a full `clone --mirror`; OR bootstrap now via `git ls-remote` for current tips + fetch-by-sha of the
  landed/PR commits, same phase-2→4 path, for the commits AIDev actually needs rather than full history.
- **Records-only** for either set ride the RT lane (da4) and don't need the gen fold.
