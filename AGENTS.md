# AGENTS.md — `bbrain`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read the installed `blood-engineering` skill for the full Blood `0.0.28` engineering laws and shipping gate.

## Blood `0.0.28` Hard Laws
- Keep new or edited functions `<= 450` lines with minimal `needs` to prevent excessive memory use in release builds.
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings) after edits (auto-syncs disk).

## Use the local Blood tools on `PATH`
- `bbrain index` then `bbrain query "<symbol or concept>"` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- Use the output compressor for verbose builds and tests. Use `--raw` or `--verbatim` for full output.
- Run the hazard scanner with `scan --repo . --json` before commit to check for races, locks and crashes.
- Run `claim-check --files <paths> --repo . --json` with the live diff tool when checking parallel worktrees.
- Use the suite's `doctor` command to verify toolchain and installed suite health.

## Repo-Specific Notes (`bbrain`)
- Run `./bbrain torture-check --all --json` (`69/69` torture checks) after indexing, WAL, semantic, or MCP edits.
- Preserve offline `< 5 ms` query latency (`<= 15 ms` on 2,500+ file repos), auto-index on first `query`/`dupes` (`--no-auto-index` opt-out), `Done != Live` status tracking (reverts/re-lands/retirements/exclusions/kill-switches/flags), leading `~/` expansion via `$HOME` + automatic parent-dir creation, DB/usage exit code `2`, `bbrain mcp --db PATH`, `BBRAIN_OFF=1` (MCP only), and zero lock errors under concurrent WAL readers.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets.

Keep per-repo source watermarks separate from Git history. Check `--full`, both workspace formats, deletion and `warnings` on GAP and ALREADY_BUILT in torture #17. Torture #18 covers features whose commit also touched surviving files (`REMOVED`, `PARTIAL_REMOVED`), #19 the relevance bar and cap of `warnings`.

Torture #20 covers the command line that agents use without flags: default repository and `~/.cache/bbrain/REPO-HASH.db`, the age of the index in every answer (`index_age_s`), the exact build command when the index is missing (with `--no-auto-index`), and errors that name the flag. `cli.blood` holds one flag table per command; it drives `--help` and the argument check, so add a new flag there first.

Torture #21–#28 (`torture_v160.blood`) cover the v1.6.0 accuracy & UX overhaul: repo Markdown docs with limitation-section tagging, synthetic `repo_profile`, top-level `const` + numeric unit aliases, `.toml`/`.yaml` stanzas, `.sh` & extensionless shebang scripts, full multi-line doc comments & body sidecar flags/env vars (#21); `-es`/`-s` stemming, protected stems, intact tech/flag/dotfile tokens, non-inflating `snake_case` boosts, noun-list preservation, `"while"` splitting, disjunctions & `"it"` context propagation (#22); multi-symbol union coverage, test down-weighting, semantic calibration (`< 0.45` on unrelated trick queries) & per-clause quota (#23); opt-out kill-switch polarity (`*_OFF`/`*_NO_*`/`NO_*`) & flag locality (#24); explicit `EXCLUDED` refusals, retirement commit precedence (`REMOVED`) & universal-claim `CONTRADICTED` guard (#25); word-boundary query-centered snippets, `is_test`/`symbol_kind`/`best_related_score` & union `gaps[].missing_terms` (#26); first-query auto-index with `"auto_indexed": true` & `--no-auto-index` refusal (#27); and linked Git worktree `git-common-dir` default DB resolution + global zero-flag `bbrain mcp` (#28).

Torture #29–#33 (`torture_v161.blood`) cover the v1.6.1 generic precision & UX release: sentence/bullet-level negation & polarity without poisoning mixed headings, safety guarantees, validators, or exception classes (#29); atomic `<REPO>_OFF` env vars + deleted-at-HEAD compound lifecycle retirement & retired constants (#30); binary stack choice (`Blood (not Rust)`), nested-manifest + shebang `repo_profile`, `"without A or B"`, pronoun carryover & `[[tests]]` isolation (#31); mirror doc (`AGENTS.md`/`CLAUDE.md`) dedup, per-file diversity & multi-doc exclusion consensus over private helpers (#32); and `bbrain status`, read-only `.git/HEAD` `stale` detection, `auto_index_ms`, `as_of_sha` & atomic `--full` rebuilds (#33).

Since `1.6.3`, the CLI uses the indexed checkout for `query --db` and `dupes --db` freshness when `--repo` is absent. Torture #33 checks fresh and changed HEADs from a different checkout. Checks #34–#35 (`torture_v162.blood`) cover sentence-local refusals, safety questions, caveat warnings, missing features, README introductions, command flags, environment keys and documented exclusions that outrank helpers. Keep engineering rules out of exclusion evidence. Verify generic fixes with synthetic fixtures.

Checks #36–#38 (`torture_v163.blood`) cover grouped integers, parenthesized lists, strong matches, absent names, production citations and refusal topics. Keep the 24-point and 60% thresholds together. Verify retirement against the named target and live backing against the checkout. Rebuild older indexes with `bbrain index --full` to add numeric aliases.

Version `1.6.4` adds torture #39 (`torture_v164.blood`). A matched bug report or fix request returns `PARTIAL` with a `verify_fix` warning. Preserve ranked hits and file locations in `already_built` and `related`. For a weaker match, require a live symbol or document whose name matches the report. Classify the original clause after matching so neutral error-handling questions, missing features, refusals and retirements keep their verdicts.

Version `1.6.5` adds checks #40–#44 in `torture_v165.blood`. Keep first builds private until publication. Serialize writers across renames and read counts inside the transaction. Only the default cache follows a linked checkout. Compare each selected Git head independently. Reuse the watch writer until the file changes. Keep Markdown, shebangs and Git exclusions consistent. Test secret boundaries, block comments, stale cards, MCP refresh, filter suggestions, text format and hit-only SHAs. Run `bbrain index --full` with all sources after upgrading to replace older pages that may contain unredacted text.

Version `1.7.0` adds checks #45–#51 in `torture_v170.blood`:
- **Schema 6** (`index.blood`): `prio` stands before `kind_code` in `idx_postings_term`. An upgrade must drop the old index first, write the version last, and run before the refresh is planned, or every row is indexed twice. Read-only queries must keep working on a schema 5 file.
- **Tiers** (`confidence.blood`): a name or a ticket alone never returns `ALREADY_BUILT` or `shipped & ON` without a record. Do not weaken this to make a test pass.
- **Briefs** (`codegraph.blood`, `investigate.blood`, `brief_text.blood`): keep a brief under 4 KB. `VERIFIED` needs a person's note and unchanged function bodies.
- **Page** (`web.blood`, `web_assets.blood`): bind to `127.0.0.1` only, check `Host` and `Origin`, load nothing from another host, and set text with `textContent`. `--readonly` never writes. Check a change of the page in a browser on a desktop and a phone width.
- **Export** (`export_site.blood`): only committed, unchanged files. New data in the export needs a check that it is public.
- A locked database waits with `Clock.sleep` and jitter. Never spin.

Version `1.8.0` adds checks #52–#60 in `torture_v180.blood`:
- **Lock-free warm reads, shared immutable blob cache & per-worktree dirty overlays (`overlay.blood`):** `open_db_ro` retries transient contention/rename races (`busy_timeout` 10 s, jittered backoff) so concurrent 8-way readers + concurrent refresh incur `0` SQLite lock failures. Linked worktrees share `<db>.blobs.db` (content-addressed immutable parsed symbols) and keep uncommitted/untracked edits isolated in `<db>.wt-<hash>.overlay.db` without locking or rebuilding the shared committed index. `--no-refresh` guarantees an instant read-only snapshot (`lock_state: "snapshot"`).
- **External `--todos-dir`, exact module-stem ranking & provenance (`index.blood`, `query.blood`, `workspace_config.blood`, `verdict.blood`):** `--todos-dir` (repeatable, `~/`-expanded, and supported via `todos_dirs` in `workspace.toml`/`.json`) indexes Markdown cards (`T*.md`, `docs/*.md`, YAML frontmatter `id`/`title`/`status`/`tags`/`supersedes`) preserving `open`/`doing`/`done`/`superseded`/`dropped`/`missing`. Exact symbol and module-stem matches (`test_foo`, `foo.py`, `FooService`) outrank incidental substring hits. JSON responses include `index_sources`, `omissions`, `omitted`, `head_rev`, `index_age_ms`, `lock_state`, `dirty_files_present`, `coverage` (`bsafe.coverage`), and capped `warnings`.
- **Proof-backed verdicts, `--base REF` & language-scoped trace (`verdict.blood`, `codegraph.blood`, `investigate.blood`):** `verdict` distinguishes `VERIFIED_PRESENT` (concrete non-test symbol + reaching test), `PARTIAL_OR_UNPROVEN` (symbol without reaching test or dynamic dispatch), `CONTRADICTORY`, and `NOT_FOUND`, with `dynamic_dispatch_caveat`. `--base REF` is honored explicitly (never silently falling back to `main`). `trace`/`impact`/`investigate` scope call-graph edges to the symbol's language family (`blood`, `python`, `shell`, `script` [TS/JS/Vue], `rust`, `go`, `c`) unless `--cross-language` is passed. `bbrain check` aliases `verify`.

Version `2.0.0` adds checks #61–#69 in `torture_v200.blood`:
- **V06 shared `.bidx` snapshot + per-worktree dirty overlay sync (`bidx_sync.blood`):** `bbrain index` and `refresh` sync `<git-common-dir>/blood-index/v1/snapshot.bidx` (committed `HEAD`) + `wt-<hash>.overlay.bidx` (or beside `--db` outside Git) via `bsafe.index`. `callers`, `can-delete`, `trace`, and `impact` read the merged `bsafe.index` view in `< 50 ms` warm (with graceful on-the-fly fallback) while preserving strict worktree isolation.
- **F43 paginated `callers` with V14 cursors & `can-delete` (`callers_engine.blood`):** `bbrain callers` returns complete paginated callers (`total`, `returned`, `truncated`, `next_cursor` via `bsafe.handle` with live tree-fingerprint revalidation rejecting `StaleTree` and `ScopeMismatch`), classifies every edge (`direct`, `method`, `wrapper_as_value`, `string_dispatch`, `fixture`, `exception`, `cleanup`, `writer`, `reader`, `subprocess`, `import`, `reexport`, `aliased_call`, `template_binding`), evaluates Python f-string interpolations and Vue template bindings as live code, and supports `--lang`, `--path`, and transitive `--depth 1..5` with cycle detection. `bbrain can-delete` reports `SAFE_TO_DELETE`, `HAS_CALLERS`, `DYNAMIC_DISPATCH_RISK`, `TEST_ONLY_REFS`, `NOT_FOUND`, or `STALE_INDEX`.
- **F46 bidirectional cross-stack `trace` & V10 changed-symbol `impact` (`cross_trace.blood`, `mcp.blood`):** `bbrain trace` traces fields and symbols bidirectionally (`--direction both|up|down`, `--depth 1..8`) across Vue/TS UI ↔ API routes ↔ Python/TS/Blood services ↔ SQL/migrations ↔ queues ↔ mocks/tests with loop cardinality hints (`potential_n_plus_1`), storage effects (`read`, `write`, `delete`, `schema_migration`), and whole-output assertion markers. `bbrain impact --base <ref>` maps changed files/symbols to impacted callers, cross-stack surfaces, and reaching tests with V14 cursors. Exposes `bbrain_callers`, `bbrain_trace`, `bbrain_impact`, and `bbrain_can_delete` in MCP.
