# bbrain Status

- **Toolchain:** Blood `0.0.23` (`bsqlite` local storage)
- **Status:** **Slice 0 Complete + Adversarial Torture Checks & Full Git-History Indexing Verified** — Offline multi-source indexer (`bbrain index` with unlimited default `--max-commits 0` + incremental `<last_sha>..HEAD`), `<5 ms` Already-Built vs. Gap query engine with explicit Done ≠ Live status & `as_of_sha` freshness (`bbrain query`), offline duplicate/already-done detector (`bbrain dupes`), and self-contained adversarial suite (`bbrain torture-check`).

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + full git history + code symbols + decisions + live-status signals) + `<5 ms` `query` / `dupes` + `torture-check` | Done | `blood check`, `blood lint` (0 findings), `blood test` (9/9 passing), `./bbrain torture-check` (8/8 PASS), release binary `./bbrain` built |
| **Slice 1:** Hybrid semantic vectors (`pkg/blas`) + thread veto/decision ingestion | Next | Catches paraphrased duplicates & historical preferences |
| **Slice 2:** Live `pkg/watch` updater + `agent-fleet` `brain` tool + `todo add` hook | Planned | Instant `<5 ms` hook behind `BBRAIN_OFF=1` |

## Adversarial Torture Checks (`bbrain torture-check`)

Self-contained, offline, public-repo-safe suite verifying **8/8 cases**:
1. **Done ≠ Live (5 cases):**
   - `done_ne_live:reverted_feature` — detects later git `Revert` commits and reports `STATUS: REVERTED` / `live_status: "reverted"` (never flat `"already built"`).
   - `done_ne_live:flag_off_engine` — detects default-OFF switches in code & config (`= False`, `= 0`, env default `"0"`) and reports `STATUS: FLAG_OFF` / `live_status: "flag OFF"` with exact `file:line`.
   - `done_ne_live:superseded_feature` — detects explicit `supersedes`/`replaces` commits/todos and reports `STATUS: SUPERSEDED` / `live_status: "superseded"`.
   - `done_ne_live:merged_adoption_unknown` — distinguishes merged commit/done todo without live symbol proof as `"merged on main / adoption unknown"`.
   - `done_ne_live:shipped_and_on` — confirms live, un-reverted, un-flagged symbols as `"shipped & ON"`.
2. **Near-Collision False-Suppression (3 cases):**
   - `near_collision:no_false_suppression_query` — distinguishes overlapping foundation (`"lane park CLI command"`) from unbuilt sub-feature (`"dependency lane park auto-wake"`), reporting `GAP` + `related` evidence and `as_of_sha: <HEAD>`, never emitting a bare `"skip"` verdict.
   - `near_collision:full_evidence_and_freshness_stamp` — verifies todo ID, `file:line`, symbol, commit SHA, date, and `as_of_sha` freshness stamp on built hits.
   - `near_collision:dupes_distinguishes_subfeature` — `bbrain dupes` labels near-collisions as `related_foundation` with explicit `shared_terms` vs `distinct_terms`.

## Slice 0 Verification & Full-History Live Benchmark (Anonymized)

Benchmarked read-only against a large local multi-language repository + todo/spec/decision corpus with **100% of git history indexed (`--max-commits 0`)**: **3,642 files**, **83,093 indexed items** (`2,387` todos, `1,019` specs, **`11,978` commits**, `66,644` code symbols, `1,065` decisions; **61,902 unique terms**, **1,437,894 postings**):

| Metric | Result | Target |
|---|---|---|
| Cold full index (all 11,978 commits + 3,642 files) | `17,137 ms` (1.44M postings) | One-time cold build |
| Warm `--git-only` refresh (HEAD unchanged) | **`1.13 ms`** (read-only probe, 0 writes) | `<10 ms` |
| Warm full refresh (3,642 files + git, 0 changes) | `189.6 ms` (`3,642/3,642` files skipped, git skipped) | Fast refresh |
| `bbrain query` latency (20-query suite) | **p50 `3.97 ms`** / p95 `4.71 ms` (min `0.69 ms`) | `<5 ms` p50 |
| `bbrain dupes` latency (10-title suite) | **p50 `3.46 ms`** / p95 `7.38 ms` (min `1.39 ms`) | `<5 ms` p50 |
| Query peak RSS | `~11.3 MB` | `<30 MB` |
| Index DB size on disk | `155 MB` | Single local `bsqlite` file |
| Network requirement | `0` calls (compile-time effect-proven: `query`/`dupes` need only `std.sys.Fs`) | 100% offline / sandbox-safe |
