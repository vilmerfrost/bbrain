# bbrain Status

- **Version** `2.0.0`
- **Toolchain:** Blood `0.0.30` (`pkg/bsqlite`, `pkg/watch`, `btelemetry 0.4.0`, `bsafe 0.4.0`)
- **Verification** Run `blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test` (`240/240` unit tests, `0` lint findings), build the release, then run `./bbrain torture-check --all` (`93/93` torture checks).

## Unreleased

- **Toolchain:** bbrain now builds with Blood `0.0.30`, and `package.blood` pins it. `bsafe`, `btelemetry`, `pkg/bsqlite` and `pkg/watch` move to their `0.0.30` versions. The page server and the watcher now declare `std.os.Libc`, because Blood asks for it where they take over a raw socket or attach a folder. Behavior is the same.
- **`VERIFIED_PRESENT` now means that it ran.** It needs a passing `btest` run that executed this exact version, or a verification by a person. A call path that is only proven from the source is the new verdict `STATICALLY_REACHED`. `query`, `dupes`, `investigate` and `verify` share the ladder and report `proof_tier`, `runtime_verified`, `runtime_witness` and `runtime_witness_stale`. If a script waits for `VERIFIED_PRESENT`, decide whether `STATICALLY_REACHED` is enough for it.
- **New static analyzer (`static_reach.blood`)** for Python, TypeScript/JavaScript, Blood, Go and Rust. It reads tokens instead of text and fails closed: dead code, skipped tests, mocks, shadowed names, uncalled closures and plain mentions prove nothing. It has limits: a real call through a receiver of unknown class stays `PARTIAL_OR_UNPROVEN` until `btest` runs it.
- **A run proves one exact definition (`def_site.blood`).** Full name, line and checkout must agree. Before, a run of a nested or replaced function of the same name, or a run in another folder with equal bytes, could verify the wrong one. Linked worktrees no longer share runs, so run `btest` once in each.
- **Constants in dead code (`const_fold.blood`).** Arithmetic, comparisons, `match`, local names, `globals()` stores, `__test__ = False` and Rust `#[cfg(any())]` no longer let a call that never runs count as `STATICALLY_REACHED`.
- **Bits and `:=` in conditions.** `if 1 & 0:`, `if ~-1:` and `if (x := False):` are dead code too. `&`, `|`, `^`, `<<`, `>>` and `~` are folded for Python and JavaScript, and all but `~` for Rust, as are numbers such as `0xff` and `0b10`. A name that `:=` stores is local from then on, also in dead code.
- **Dead definitions hide nothing.** With `def target` and a second one behind `if False:`, `query` cited the dead one while the other commands cited the one that ran. All commands now ask `locate_proven` and cite the same line.
- **`dupes target` finds the method `A.target`**, as `query`, `verify` and `investigate` do. With `A.target` and `B.target` the plain name means both, and `B.target` picks one.
- **`coverage` names what was searched.** Without `--repo-filter`, an index of several repositories reports `all_indexed_repos (2: a, b)`. Before, it named only the repository of `--repo`. The new field `scope_kind` tells `single_repo`, `repo_filter`, `all_indexed_repos` and `index` apart.
- **Packs and wording.** A definition slice in `impact` and `investigate` ends with the function. A test slice names the definition that it proves. An answer with `runtime_verified: true` no longer says "behavior not verified".
- **New command `brief-edit` and MCP tool `bbrain_brief_edit`** (12 tools in total), **`--pack` / `--budget-tokens`** on `ask`, `impact` and `investigate`, and `bedit` commands among the next steps.
- **Property tests (`prop_tests.blood`)** check four laws on generated programs in every `blood test`.
- **Fixed:** Python code inside a triple-quoted string no longer counts as a symbol. Indexes refresh themselves for this. Words such as `retrieval(` or a comment about `eval()` no longer raise the dynamic dispatch caveat. Records about one part of a question no longer contradict another part.
- **MCP contracts:** a `repo_filter` that names no indexed repository is an error in every tool, and in `bbrain ask` inventory questions. `bbrain_map` reports a damaged index, or a missing `db` that the caller named, instead of an empty history. A request `id` must be a string, a number or `null`, and `"id":null` now gets a reply. `Content-Type` may come before `Content-Length`.
- **New MCP tool `bbrain_status`:** index health without a refresh. `bbrain status` also prints the head and the dirty file count.
- **Centrality:** hubs are counted per language and qualified name. Before, all methods with the same short name shared one count.
- **Dependencies:** the vector math for semantic search is now plain Blood with the same results, so `pkg/blas` is gone.
- **A `--db` inside the repository no longer ends its own cursors.** Outside Git, bbrain indexed its own snapshot in `blood-index/v1/` and the database as source. Page 2 of `list`, `callers` or `trace` then failed with `StaleTree`, `can-delete --no-refresh` always said `STALE_INDEX`, and `map` showed `blood-index` as a subsystem. In Git, a database made between two pages had the same effect on cursors. Files that bbrain writes itself no longer count, also with a relative or linked `--db` path. Real changes still return `StaleTree`.
- **Real-world accuracy & cross-language pass (`EXTRACT_REV = 5`, `+93` unit tests):**
  - **Scoped caller resolution & deletion safety (`callers_engine.blood`):** Callers filter by language, Blood package, `priv`, imports, and receiver type (including inline TypeScript interface service properties for unique distinctive methods), classify Blood↔C `extern` bindings (`ffi_binding`, single- and multi-line) and SQL RPC callers (`sql_rpc`), warn on multi-definition ambiguity (`ambiguity_warning`, `by_language`), and protect exported/service/trait/entrypoint symbols with `EXPORTED_NO_LOCAL_CALLERS` and `ENTRYPOINT`.
  - **Index coverage (`index.blood`, `extract_docs.blood`, `bidx_sync.blood`):** Indexes C files/bindings, `${VAR}` references, TypeScript factory methods, and extensionless `#!` scripts up to 1 MiB; skips untracked media folders in Git diffs and walks while honoring tracked ones.
  - **Honest `ask`, `query`, `dupes` & `investigate` (`ask.blood`, `query.blood`, `investigate.blood`, `clause_nlp.blood`):** Reports `GAP` with `unmatched_terms` and `RELATED_ONLY` when defining terms are absent, supports `existence_check` and commit-log `history` intents, fixes qualified `file.symbol` resolution across `query`/`investigate`/`verify`/`impact`, fixes multi-word `--pack` retrieval and UTF-8 JSON escaping in `ask`, and removes false `EXCLUDED` / `n+1` reports on pure helpers.
  - **Maps, `brief-edit`, cross-stack tracing & inventories (`repo_map.blood`, `edit_brief.blood`, `cross_trace.blood`, `inventory.blood`):** Production-only scoped `map` hub centrality with `omitted_subsystems` and frontend entrypoints; full git churn + FFI/transitive test wiring (`via ...`) + `--db`-derived hints in `brief-edit`; exact `ui_to_api` prefix folding, Blood static receiver precision, and Drizzle/SQL table tracing in `trace`/`impact`.
- **Torture checks `#80–#83` (`torture_mcp_contract.blood`), `#84–#91` (`torture_witness.blood`) and `#92–#93` (`torture_own_files.blood`)** cover these points.

## 2.0.0

- **V06 shared Pure-Blood `.bidx` index sync (`bidx_sync.blood`):** `bbrain index`, `bbrain watch --once` and every automatic incremental refresh atomically write `<git-common-dir>/blood-index/v1/snapshot.bidx` (committed `HEAD`) + per-worktree `wt-<hash>.overlay.bidx` (or beside `--db` outside Git) using `bsafe.index 0.4.0`. `callers`, `can-delete`, `trace`, and `impact` load the merged view (typically `< 50 ms` warm on lightly loaded hosts, depending on workload; `0` locks, strict worktree isolation preserved).
- **F43 paginated `callers` & `can-delete` (`callers_engine.blood`):** Complete paginated callers with V14 opaque read-revalidated `bsafe.handle` cursors (`StaleTree` & `ScopeMismatch` rejection, zero dropped edges), rich edge-evidence labels (`direct`, `method`, `wrapper_as_value`, `string_dispatch`, `fixture`, `exception`, `cleanup`, `writer`, `reader`, `subprocess`, `import`, `reexport`, `aliased_call`, `template_binding`), Python f-string & Vue template binding support, `--lang`/`--path`/`--depth 1..5` (cycle-safe), and structured `can-delete` verdicts (`SAFE_TO_DELETE`, `HAS_CALLERS`, `DYNAMIC_DISPATCH_RISK`, `TEST_ONLY_REFS`, `NOT_FOUND`, `STALE_INDEX`).
- **F46 bidirectional cross-stack `trace` & V10 changed-symbol `impact` (`cross_trace.blood`, `mcp.blood`):** Bidirectional tracer across Vue/TS UI ↔ API routes ↔ Python/TS/Blood services ↔ SQL/migrations ↔ queues ↔ mocks/tests with loop cardinality hints (`potential_n_plus_1`), storage effects (`read`, `write`, `delete`, `schema_migration`), reaching tests, mocked boundaries, and whole-output assertion flags; `--base <ref>` changed-symbol impact with V14 cursors; and 7 new MCP tools (`bbrain_ask`, `bbrain_map`, `bbrain_list`, `bbrain_callers`, `bbrain_trace`, `bbrain_impact`, `bbrain_can_delete`). `bbrain mcp` speaks JSON-RPC 2.0 on stdio and rejects `--json` with exit `2`.
- **Torture checks `#61–#79` (`torture_v200.blood`, `torture_sota.blood`):** Adversarial verification covering shared `.bidx` worktree isolation + per-DB non-Git `.bidx` isolation + warm latency, V14 cursor revalidation + edge evidence + `can-delete`, 6-layer cross-stack `trace` (with lossless `>180`-file / `>600`-hop pagination, honest `truncated: true` at the 50,000-hop ceiling or any scope limit, `--max-hops 1..5000`, mounted FastAPI route dedup, and `<= 24 KiB` text pagination) + `impact`, B1–B6 regressions, Python f-string / Vue template binding callers, SOTA `ask` (`--max`, `--depth 1..8`, `--budget-lines`, `--todos-dir`, `--no-refresh`, `--no-auto-index`), `map`/`onboard` (`--focus`, `--depth 1..6`, `--max` up to 200 with `total_entrypoints`/`index_truncated`, `--budget-lines`, `--no-refresh`, `--no-auto-index`), and `list` (`--missing-auth`, `--target`, `--focus`, `--max 1..500`, `--cursor`, `--no-refresh`) synthesis, CLI & MCP auto-freshness parity (including 425-file non-Git same-size edits, 1,500-file non-Git new-file discovery, and skipped non-UTF-8/Latin-1 tracking without redundant refreshes), truncation guards, byte-offset quoted SQL CTE + `SELECT DISTINCT` precision, Alembic DDL tracing, zero-JOIN indexed `query`/`verdict` speed with class/receiver-bound static call paths, multi-segment `mod.Class.method` `dupes` lookup, Python/TS import alias resolution, `bbrain help <cmd|alias>` non-executing routing, duplicate boolean flag rejection, and strict CLI `--repo` & MCP cursor/type/repo-directory validation.

## 1.8.0

- **Lock-free warm reads & worktree overlays:** 10 s `busy_timeout` + transient read retry (`0` SQLite lock errors under 8-way concurrent readers + concurrent refresh), shared immutable `<db>.blobs.db` content-addressed symbol cache, isolated per-worktree `<db>.wt-<hash>.overlay.db` dirty/untracked overlays, and `--no-refresh` instant read-only snapshots.
- **External `--todos-dir`, stem ranking & provenance:** YAML frontmatter & Markdown card metadata (`id`, `title`, `status`, `tags`, `supersedes`) preserving `open`/`doing`/`done`/`superseded`/`dropped`/`missing`, `todos_dirs` in workspace configs, exact symbol/module-stem ranking (`test_foo`, `foo.py`, `FooService`), and JSON provenance (`index_sources`, `omissions`, `omitted`, `head_rev`, `index_age_ms`, `lock_state`, `dirty_files_present`, `coverage`).
- **Proof-backed verdicts, `--base REF` & language-scoped trace:** `VERIFIED_PRESENT` (in 1.8.0 and 2.0.0 a static call path was enough; see "Unreleased"), `PARTIAL_OR_UNPROVEN`, `CONTRADICTORY`, `NOT_FOUND`, explicit `dynamic_dispatch_caveat`, explicit `--base REF` (never hardcoding `main`), `bbrain check` alias for `verify`, and language-family scoped call-graph edges (with `--cross-language` opt-in).

## 1.7.0

- **Schema 6** reads all kinds of a term in one index range. On 7,733 items from 8 repositories, 21 of 21 queries gave the same answer as 1.6.5, on the old file and on the upgraded one. The upgrade took 3.9 s on a Linux VM. Query times at this size did not change measurably.
- **Locks:** a busy database now waits with short random sleeps. Before, it used a full CPU core.
- **Honest statuses:** `SYMBOLS_FOUND` and `CODE_FOUND` replace `ALREADY_BUILT` where only a name or a ticket matched.
- **New commands:** `investigate`, `impact`, `trace`, `verify`, `web` and `export-site`, and the MCP tool `bbrain_investigate`.
- **Limits:** the call graph is static and matches names. A brief over 8 repositories took about 0.3 s, because it reads the sources each time.

## 1.6.5

Cold builds publish a complete file. Warm updates commit rows, counts and watermarks together. Writers share a lock. The default cache follows the last indexed worktree. Explicit databases keep independent roots. Freshness uses each repository's Git head. Unchanged refreshes update the timestamp at most once every 15 minutes.

The posting index now seeks by term, kind and priority with one shared row limit. On macOS arm64, seven runs on the same synthetic 108,001-item database gave these median query times. The terms occurred in comments. Ranked JSON matched after excluding age and timing.

| Query | 1.6.4 | 1.6.5 |
|---|---:|---:|
| `queue path` | 41.95 ms | 1.28 ms |
| `handle path` | 26.16 ms | 1.14 ms |

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + full git history + code symbols + decisions + live-status signals) + `<5 ms` `query` / `dupes` + `torture-check` | Done | `blood check`, `blood lint` (0 findings), `./bbrain torture-check` (8/8 PASS) |
| **Slice 1:** Multi-repo indexing (`--repo` repeatable) + structured veto ingestion (`--vetoes` MD/JSONL, secret-filtered) + offline hybrid semantic vectors (L2 cosine + char 3/4-gram + concept projection) | Done | Zero-keyword-overlap paraphrases (e.g. `"prevent double billing"` -> `"idempotent queue commit"`, `"stop stale lock takeover"` -> `"monotonic fencing token"`) retrieved offline while exact BM25/symbol boosts stay dominant |
| **Slice 2:** Live `pkg/watch` incremental refresher (`bbrain watch`) + offline stdio JSON-RPC 2.0 MCP server (`bbrain mcp` exposing `bbrain_query` & `bbrain_dupes`, NDJSON + `Content-Length`, `BBRAIN_OFF=1` kill switch) | Done | `blood check`, `blood lint` (0 findings), `blood test` (13/13 passing), `./bbrain torture-check` (8/8 PASS) |
| **Round 2 Hardening:** Compound-intent clause breakdown + `<3 ms` `--repo-filter` + chronological revert-then-reland live status + WAL `busy_timeout`/`BEGIN IMMEDIATE`/passive checkpoints + centralized secret-fence redaction + `stress-test` + `14/14` adversarial torture suite | Done | `blood check`, `blood lint` (0 findings), `blood test` (**14/14 PASS**), `./bbrain torture-check --all` (**14/14 PASS**), `./bbrain stress-test` (**PASS**, `0` busy errors, `0` MCP crashes) |
| **Mega-Repo Scale Pass:** C/C++/Header/Rust/Go symbol extraction + streaming chunked indexing + cold deferred index build + `--reverse --no-renames` zero-copy git log streaming + O(N) indexed revert matching + `prio` title/ref-first covering index + single-seek Phase B intersection | Done | Verified on `torvalds/linux` (**1,001,463** items / **11.49M** postings, **p50 `3.19 ms`** / **p95 `5.94 ms`**, **`12.16 MB`** query RSS) & `microsoft/vscode` (**174,335** commits + **136,136** symbols, **p50 `5.91 ms`** / **p95 `9.46 ms`**, **`1.12 ms`** warm `--git-only` refresh); `blood test` **15/15 PASS**, `torture-check --all` **14/14 PASS** |
| **v1.5:** no flags needed inside a repository, index age in every answer, faster refresh, one help page per command | Done | `28/28` tests, `20/20` torture checks, `0` lint findings, `0` hazards in the source scan |

## v1.5 Summary

Median, same input, Apple Silicon macOS, the previous release compared with `1.5.0`:

| Workload | Time | Peak memory |
|---|---|---|
| `index`, nothing changed, 2 repositories | 18.1 → 13.6 ms | 8.8 → 8.8 MiB |
| `index`, nothing changed, 4 repositories | 28.9 → 15.3 ms | 8.8 → 8.8 MiB |
| `index`, first run | 3.10 → 3.04 s | 73.6 → 74.1 MiB |
| `query` | 4.6 → 4.6 ms | 10.0 → 10.1 MiB |
| `dupes` | 3.9 → 4.0 ms | 9.0 → 9.1 MiB |

- The refresh asks Git about all repositories together, up to 8 at a time. The first index and the queries did not get faster: SQLite takes most of that time, and starting the process takes about half of a query.
- The first build creates all secondary indexes in one transaction.
- `watch` first catches up with changes made while it was not running.

## Adversarial Torture Checks (`bbrain torture-check --all`)

The offline suite covers 91 cases.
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

4. **Ingestion and deletion**
   - `#15 jsonl_standalone_stdin_upsert_and_query` verifies updates without duplicate entries.
   - `#16 deleted_commit_without_revert` verifies that full and incremental indexes report `REMOVED` after a normal file deletion.
   - `#17 workspace_watermark_and_warnings` checks both config formats, filtered hits, warnings, changed paths and zero-work refresh.
   - `#18 multi_file_commit_feature_removed` deletes a feature whose commit also touched a surviving file and expects `REMOVED` or `PARTIAL_REMOVED`, also after `--full`; moved and unrelated features stay `ALREADY_BUILT`.
   - `#19 warning_relevance_and_cap` mixes 400 traps that share one generic word with one real match and expects only the match.
5. **Search and verdicts**
   - #21–#28 cover extraction, tokenization, ranking, flags, exclusions, snippets, auto-indexing and worktree paths.
   - #29–#39 cover negation, retirement, profiles, document consensus, freshness, refusals, numbers, provenance and bug reports.
6. **Index lifecycle and agent output**
   - #40 interrupts a cold build and races queries and refreshes.
   - #41 checks linked worktrees, packed refs, stale MCP refresh and deleted branches.
   - #42 checks watched Markdown, scripts, running commit totals, filtered freshness and stale cards. The CLI suite advances Git just before full, incremental and live watch history reads. It compares unique commit rows and stored counts with Git at each recorded SHA, then checks catch-up and no-op passes.
   - #43 checks MCP filter errors, compact cards and matching repository SHAs.
   - #44 checks ignored files, redaction, searchable words and block comments.
   - #45 and #46 check queries on a schema 5 file and its upgrade without duplicate rows.
   - #47 checks that names and tickets alone are never called shipped.
   - #48 checks the four briefs by CLI and MCP, and an untested change in `verify --diff`.
   - #49 sends 23 requests to the page: every endpoint, foreign hosts and origins, bad input and read-only mode. The CLI suite also starts and stops the real program.
   - #50 checks notes, and that a verification expires when the code changes.
   - #51 checks that an export holds committed code only, and no private paths, addresses, secrets or cards. It checks HTTP 403 for credential directories, private and mixed commits in the export, and spaced INI assignments in both diffs and exports.
7. **Proof**
   - #84 and #85 check that a run counts only for the definition and the checkout that ran.
   - #86 checks 26 dead calls and 9 live ones in `query`, `dupes`, `investigate` and `verify`.
   - #87 and #88 check the wording of a verified answer and the bounds of `--pack` definitions.
   - #89 checks that a definition in dead code never hides the one that ran, and that all four commands cite one line.
   - #90 checks that `dupes` finds a method by its plain name and keeps two owners apart.
   - #91 checks the scope in `coverage` with one repository, with two, and with `--repo-filter`.
   - #92 checks that files which bbrain writes beside a `--db` inside the repository end no cursor and make no index stale.
   - #93 checks that an edit, a new file and a deleted file in the same folders still do.

## Historical concurrency and scale measurements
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
| **Network Requirement** | `0` outgoing calls (only `bbrain web` opens a port, on `127.0.0.1`) | 100% offline |

## Public OSS Mega-Repo Stress Benchmarks (`torvalds/linux` & `microsoft/vscode`)

Benchmarked in an isolated disposable temp directory (100% removed after benchmarking) against real multi-million-LOC / 100k+-commit open-source repositories:

| Repository | Scale Indexed | Cold Index Time & Peak Memory | Warm `--git-only` Refresh | `query` (30 queries, warm cache) | `dupes` (10 queries, warm cache) | Query Peak RSS |
|---|---|---|---|---|---|---|
| **`torvalds/linux`** (`--depth=1`, `~35M` LOC) | **`72,527`** files scanned · **`1,001,463`** items (`1,001,462` C/H/Rust/Py symbols) · **`11,491,802`** postings · `929,243` unique terms · `1.2 GB` DB | **`83.26 s`** · **`179.0 MB`** RSS (`173.5 MB` footprint) *(before: stalled `>224 s` at `1.24 GB+` RSS)* | — | **p50 `3.19 ms`** · **p95 `5.94 ms`** · max `8.67 ms` *(cold-cache p50 `26.00 ms`)* | **p50 `0.85 ms`** · **p95 `1.47 ms`** · max `1.52 ms` | **`12.16 MB`** (`7.09 MB` footprint) |
| **`microsoft/vscode`** (`174k+` commits + TS/JS) | **`16,541`** files scanned · **`310,471`** items (**`174,335`** commits + **`136,136`** TS/JS symbols) · **`4,712,148`** postings · `284,180` unique terms · `456 MB` DB | **`34.61 s`** *(incl. `11.89 s` `git log`)* · **`262.9 MB`** private footprint *(before: hung in `git log` + `O(N×R)` revert loop)* | **`1.12 ms`** (`5.97 MB` RSS) | **p50 `5.91 ms`** · **p95 `9.46 ms`** · max `19.54 ms` *(cold-cache p50 `17.74 ms`)* | **p50 `4.91 ms`** · **p95 `6.56 ms`** · max `6.97 ms` | **`18.64 MB`** (`13.59 MB` footprint) |

### Key Mega-Scale Bottlenecks Fixed
- **Streaming chunked indexing + cold deferred index creation (`index.blood`):** Replaced full-repo in-memory buffering (`updates: Vec<FileUpdate>`) and single giant uncommitted transaction with bounded `500`-file / `8,000`-item transactions, periodic passive WAL checkpoints, and deferred cold `CREATE INDEX`, cutting `torvalds/linux` peak indexer RSS from `1.24 GB+` to **`179.0 MB`** (`7×` lower) and `linux/fs` cold index time by `3–4.8×` (`7.79–12.39 s` -> `2.56 s`).
- **`git log --reverse --no-renames` + zero-copy stdout streaming + `O(N)` indexed revert matching (`index.blood`):** Eliminated promisor/rename blob stall on `microsoft/vscode` (`174,335` commits), replaced `O(commits × active_reverts)` linear scans with `O(1)` hash-indexed revert lookup, and streamed commits zero-copy directly from `stdout` without allocating a 1.18M-line vector or 174k-commit array (`413.1 MB` -> `262.9 MB` private footprint).
- **Single-pass tokenization + zero-alloc secret pre-filter + lean posting hygiene (`index.blood`, `semantic.blood`):** Eliminated triple tokenization and redundant bulk `item_vectors` writes during indexing (computing cosine vectors on-the-fly for the `<=20` hydrated candidates at query time), added a zero-allocation byte pre-filter to `contains_secret_material`, and trimmed noisy language-keyword postings from symbol bodies.
- **Schema v5 `prio` title/ref-first covering index + single-seek Phase B candidate intersection (`index.blood`, `query.blood`):** Added `prio` (`0` = title/ref, `1` = body) to `idx_postings_term` and replaced `768`-seek per-term probing with single-seek per-candidate `idx_postings_item` intersection (`16×` fewer B-tree seeks), delivering **`3.19 ms` p50** on `1.00M` Linux symbols (`11.49M` postings) and **`5.91 ms` p50** on `310k` VS Code items (`174k` commits) with **`<19 MB` query RSS**.
