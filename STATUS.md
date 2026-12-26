# bbrain Status

- **Toolchain:** Blood `0.0.23` (`pkg/bsqlite`, `pkg/blas`, `pkg/watch`)
- **Status:** **Slice 0 + Slice 1 + Slice 2 Complete** — 100% offline multi-repo indexer (`bbrain index` with repeatable `--repo`, `--vetoes`, secret-fence exclusion, unlimited default `--max-commits 0` + incremental `<last_sha>..HEAD`), hybrid lexical BM25 + `pkg/blas` semantic vector search (`semantic.blood`), `<5 ms` p50 Already-Built vs. Gap query engine with explicit Done ≠ Live status & `as_of_sha` freshness (`bbrain query`), offline duplicate detector (`bbrain dupes`), native `pkg/watch` incremental auto-refresher (`bbrain watch`), thin stdio JSON-RPC 2.0 MCP server behind `BBRAIN_OFF=1` (`bbrain mcp`), and self-contained adversarial suite (`bbrain torture-check`).

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + full git history + code symbols + decisions + live-status signals) + `<5 ms` `query` / `dupes` + `torture-check` | Done | `blood check`, `blood lint` (0 findings), `./bbrain torture-check` (8/8 PASS) |
| **Slice 1:** Multi-repo indexing (`--repo` repeatable) + structured veto ingestion (`--vetoes` MD/JSONL, secret-filtered) + offline hybrid semantic vectors (`pkg/blas` L2 cosine + char 3/4-gram + concept projection) | Done | Zero-keyword-overlap paraphrases (e.g. `"prevent double billing"` -> `"idempotent queue commit"`, `"stop stale lock takeover"` -> `"monotonic fencing token"`) retrieved offline while exact BM25/symbol boosts stay dominant |
| **Slice 2:** Live `pkg/watch` incremental refresher (`bbrain watch`) + offline stdio JSON-RPC 2.0 MCP server (`bbrain mcp` exposing `bbrain_query` & `bbrain_dupes`, NDJSON + `Content-Length`, `BBRAIN_OFF=1` kill switch) | Done | `blood check`, `blood lint` (0 findings), `blood test` (13/13 passing), `./bbrain torture-check` (8/8 PASS), release binary `./bbrain` built |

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

## Slice 1 + Slice 2 Verification & Live Benchmark (Anonymized)

Benchmarked read-only against a large local multi-language repository + todo/spec/decision corpus with **100% of git history indexed (`--max-commits 0`)**: **3,642 files**, **83,093 indexed items** (`2,387` todos, `1,019` specs, **`11,978` commits**, `66,644` code symbols, `1,065` decisions; **61,902 unique terms**, **1,437,894 postings**) with **hybrid semantic scoring enabled**:

| Metric | Result | Target |
|---|---|---|
| `bbrain query` latency (20-query suite, 83,093 items, hybrid semantic) | **p50 `3.54 ms`** / p95 `10.67 ms` (min `1.28 ms`) | `<10 ms` (p50 `<5 ms`) |
| `bbrain dupes` latency (10-title suite, 83,093 items, hybrid semantic) | **p50 `3.91 ms`** / p95 `5.49 ms` (min `1.40 ms`) | `<5 ms` p50 |
| Query peak RSS | **`~8.02 MB`** | `<30 MB` |
| Live `bbrain watch` incremental file update (WAL + `pkg/watch`) | **`12.19 ms`** per save | `<20 ms` |
| Live `bbrain watch` idle RSS | **`11.05 MB`** | `<20 MB` |
| Cold full index (all 11,978 commits + 3,642 files) | `17,137 ms` (1.44M postings) | One-time cold build |
| Warm `--git-only` refresh (HEAD unchanged) | **`1.13 ms`** (read-only probe, 0 writes) | `<10 ms` |
| Index DB size on disk | `155 MB` | Single local `bsqlite` file |
| Verification suites | `blood check` OK · `blood lint` 0 findings · `blood test` **13/13 PASS** · `./bbrain torture-check` **8/8 PASS** | Zero failures |
| Network requirement | `0` calls (no `.Net` cap anywhere; `query`/`dupes` need only `std.sys.Fs`, `mcp` needs only `std.sys.Env`/`Fs`/`Stdio`) | 100% offline / sandbox-safe |
