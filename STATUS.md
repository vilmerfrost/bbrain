# bbrain Status

- **Toolchain:** Blood `0.0.23` (`pkg/bsqlite`, `pkg/blas`, `pkg/watch`)
- **Status:** **Slice 0 + Slice 1 + Slice 2 + Round 2 Concurrency/Torture Hardening Complete** — 100% offline multi-repo indexer (`bbrain index` with repeatable `--repo`, `--vetoes`, centralized secret-fence redaction across all indexed items & signals, symlink-cycle & binary/20 MB guards, unlimited default `--max-commits 0` + incremental `<last_sha>..HEAD`, precomputed `meta.repo_bounds`), hybrid lexical BM25 + `pkg/blas` semantic vector search (`semantic.blood`), `<5 ms` p50 compound-intent Already-Built vs. Gap query engine with `--repo-filter <name>`, chronological revert-then-reland live-status resolution & `as_of_sha` freshness (`bbrain query`), offline duplicate detector (`bbrain dupes`), native `pkg/watch` incremental auto-refresher with delete/rename pruning & WAL `busy_timeout` + `BEGIN IMMEDIATE` + passive checkpointing (`bbrain watch`), fail-open stdio JSON-RPC 2.0 MCP server behind `BBRAIN_OFF=1` (`bbrain mcp`), concurrency & scale stress suite (`bbrain stress-test`), and 14-check adversarial torture suite (`bbrain torture-check --all`).

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + full git history + code symbols + decisions + live-status signals) + `<5 ms` `query` / `dupes` + `torture-check` | Done | `blood check`, `blood lint` (0 findings), `./bbrain torture-check` (8/8 PASS) |
| **Slice 1:** Multi-repo indexing (`--repo` repeatable) + structured veto ingestion (`--vetoes` MD/JSONL, secret-filtered) + offline hybrid semantic vectors (`pkg/blas` L2 cosine + char 3/4-gram + concept projection) | Done | Zero-keyword-overlap paraphrases (e.g. `"prevent double billing"` -> `"idempotent queue commit"`, `"stop stale lock takeover"` -> `"monotonic fencing token"`) retrieved offline while exact BM25/symbol boosts stay dominant |
| **Slice 2:** Live `pkg/watch` incremental refresher (`bbrain watch`) + offline stdio JSON-RPC 2.0 MCP server (`bbrain mcp` exposing `bbrain_query` & `bbrain_dupes`, NDJSON + `Content-Length`, `BBRAIN_OFF=1` kill switch) | Done | `blood check`, `blood lint` (0 findings), `blood test` (13/13 passing), `./bbrain torture-check` (8/8 PASS) |
| **Round 2 Hardening:** Compound-intent clause breakdown + `<3 ms` `--repo-filter` + chronological revert-then-reland live status + WAL `busy_timeout`/`BEGIN IMMEDIATE`/passive checkpoints + centralized secret-fence redaction + `stress-test` + `14/14` adversarial torture suite | Done | `blood check`, `blood lint` (0 findings), `blood test` (**14/14 PASS**), `./bbrain torture-check --all` (**14/14 PASS**), `./bbrain stress-test` (**PASS**, `0` busy errors, `0` MCP crashes) |

## Adversarial Torture Checks (`bbrain torture-check --all`)

Self-contained, offline, public-repo-safe suite verifying **14/14 cases**:
1. **Done ≠ Live (5 cases):**
   - `done_ne_live:reverted_feature` — detects later git `Revert` commits and reports `STATUS: REVERTED` / `live_status: "reverted"` (never flat `"already built"`).
   - `done_ne_live:flag_off_engine` — detects default-OFF switches in top-level code & config (`= False`, `= 0`, env default `"0"`) while ignoring indented local counters, reporting `STATUS: FLAG_OFF` / `live_status: "flag OFF"` with exact `file:line`.
   - `done_ne_live:superseded_feature` — detects explicit `supersedes`/`replaces` commits/todos and reports `STATUS: SUPERSEDED` / `live_status: "superseded"`.
   - `done_ne_live:merged_adoption_unknown` — distinguishes merged commit/done todo without live symbol proof as `"merged on main / adoption unknown"`.
   - `done_ne_live:shipped_and_on` — confirms live, un-reverted, un-flagged symbols as `"shipped & ON"`.
2. **Near-Collision False-Suppression (3 cases):**
   - `near_collision:no_false_suppression_query` — distinguishes overlapping foundation (`"lane park CLI command"`) from unbuilt sub-feature (`"dependency lane park auto-wake"`), reporting `GAP` + `related` evidence and `as_of_sha: <HEAD>`, never emitting a bare `"skip"` verdict.
   - `near_collision:full_evidence_and_freshness_stamp` — verifies todo ID, `file:line`, symbol, commit SHA, date, and `as_of_sha` freshness stamp on built hits.
   - `near_collision:dupes_distinguishes_subfeature` — `bbrain dupes` labels near-collisions as `related_foundation` with explicit `shared_terms` vs `distinct_terms`.
3. **Round 2 Adversarial & Concurrency Suite (6 new cases):**
   - `#9 watch_delete_rename_no_ghosts` — creates, indexes, deletes, and renames files under live `pkg/watch` and proves deleted/renamed-away symbols vanish completely (`0` ghost hits) while renamed targets index cleanly.
   - `#10 hostile_files_20mb_binary_bad_utf8` — drops a `20 MB` binary/minified blob, invalid UTF-8 bytes, broken syntax, and symlink cycles into a watched repo and proves `0` crashes, `0` hangs, and clean skipping while healthy siblings index normally.
   - `#11 secret_fence_zero_leak_db_and_output` — places `.env`, `*.pem`, `id_rsa`, and inline tokens (`ghp_...`, `sk-...`, `AKIA...`) across source files, commit messages, and veto files, then raw-scans SQLite DB + WAL/SHM bytes and `query`/`dupes`/`mcp` outputs to prove `0` leaked secret bytes.
   - `#12 revert_then_reland_is_live` — verifies both double-revert (`Revert "Revert ..."`) and fresh re-implementation commits chronologically cancel earlier reverts and resolve to `shipped & ON`, while an un-relanded revert stays `REVERTED`.
   - `#13 compound_built_plus_gap_split` — verifies natural compound queries cleanly decompose into `BUILT / LIVE` parts (with `live_status`, `file:line`, `commit_sha`, `as_of_sha`) and `GAP / UNBUILT` parts with zero false suppression.
   - `#14 concurrent_wal_and_mcp_fail_open` — runs a multi-process WAL read+write storm (`0` `SQLITE_BUSY` / lock errors) plus malformed JSON, non-JSON stream lines, missing-DB overrides, and `BBRAIN_OFF=1` kill-switch calls against `bbrain mcp` (`0` crashes, strict fail-open).

## Round 2 Concurrency Stress & Multi-Repo Scale Benchmarks (Anonymized)

Benchmarked strictly read-only into an isolated temp DB against **9 local multi-language repositories** (1 large monorepo + 8 Blood/tool repositories) with **100% of git history indexed (`--max-commits 0`)**: **3,128 files**, **89,970 indexed items** (**12,706 commits**, **77,260 code symbols**, **51,494 unique terms**, **1,307,685 postings**, `159.34 MB` DB on disk), plus multi-process WAL storm & 500-call MCP hammer:

| Benchmark / Metric | Result | Target |
|---|---|---|
| **Active WAL Read+Write Storm** (`600` concurrent processes: `450` `query` + `150` `dupes`, `8` parallel readers, live `bbrain watch` + `40` rapid saves/commits/indexes) | **`0` `SQLITE_BUSY` / `0` errors** · **p50 `0.95 ms`** / p95 `9.08 ms` (`1,062 ms` wall) | `0` busy errors |
| **MCP Hammer Test** (`500` rapid JSON-RPC 2.0 calls: `400` valid + `100` malformed/missing-DB/unknown + `20` `BBRAIN_OFF=1`, stdio pipe + in-process) | **`0` crashes** · `100/100` fail-open · **p50 `0.35 ms`** / p95 `0.43 ms` (max `0.59 ms`) | `0` crashes, sub-ms p50 |
| **Multi-Repo Global `bbrain query`** (`9` repos, `89,970` items, hybrid semantic) | **p50 `1.30 ms`** / **p95 `2.77 ms`** | `<5 ms` p50 |
| **Multi-Repo Scoped `--repo-filter <name>`** (`9` repos, `89,970` items, `meta.repo_bounds` covering-index seek) | **p50 `2.80 ms`** / **p95 `5.71 ms`** | `<5 ms` p50 |
| **Multi-Repo `bbrain dupes`** (`9` repos, `89,970` items, hybrid semantic) | **p50 `1.25 ms`** / **p95 `1.56 ms`** | `<5 ms` p50 |
| **Query Peak RSS** (`89,970`-item multi-repo DB) | **`11.09 MB`** global / **`17.94 MB`** scoped | `<30 MB` |
| **Cold 9-Repo Full Index** (`3,128` files + `12,706` commits, `1.31M` postings) | `12,509 ms` | One-time cold build |
| **Live `bbrain watch` Incremental Update** (WAL + `pkg/watch`, from Slice 2 baseline) | `12.19 ms` per save (`11.05 MB` idle RSS) | `<20 ms`, `<20 MB` |
| **Verification Suites** | `blood check` OK · `blood lint` **0 findings** · `blood test` **14/14 PASS** · `./bbrain torture-check --all` **14/14 PASS** · `./bbrain stress-test` **PASS** | Zero failures |
| **Network Requirement** | `0` calls (no `.Net` cap anywhere; 100% offline / sandbox-safe) | 100% offline |
