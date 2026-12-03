# Targeted / one-off grabs — add specific commits (and their trees) to gen between version cuts

> **DRAFT — isaac's synthesis, pending clone0/da5 confirmation of the authoritative "objects-live-
> sooner" fold procedure** (see `coord/isaac/ASK-clone0-oneoff-gen-golive.md`). Do NOT treat the
> gen-fold mechanics (phase 3 below) as sanctioned until clone0 confirms the serialization/queue with
> the live append driver. The fetch (phases 1–2) and reader side are established; the live-gen fold is
> what must follow clone0's standard, not an invented path.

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
