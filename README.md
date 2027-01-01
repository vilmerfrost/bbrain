<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bbrain" height="56">
</picture>

bbrain tells a coding agent what is already built, what is live (vs. reverted, retired, superseded, excluded, or behind a flag), and what is still a gap — before it builds the same thing twice. Written in [Blood](https://blood-lang.org), it indexes multi-repo code symbols (Python, Blood, TypeScript/JS, C/C++, Rust, Go, shell & shebang scripts), repository documentation, policy configs, full git history, todos, specs, and past decisions into one local SQLite file with hybrid lexical BM25 + offline semantic search, live `pkg/watch` auto-refresh, and a stdio MCP server — making **no outgoing network calls**.

## Start

Inside a Git or Blood repository no setup or flag is needed:

```sh
bbrain map                                             # instant polyglot architecture map & onboarding (`bbrain onboard`)
bbrain ask "how does user access control work?"        # confidence-tagged Knowledge Brief + connected flow + Explore deeper
bbrain list routes --missing-auth                      # exact repo inventory (routes, tables, cli, auth, env, jobs, tests)
bbrain ask "which routes are missing auth?"            # routes inventory questions straight to the native inventory engine
bbrain callers parse_header --depth 2 --limit 25 --json # complete paginated callers + V14 cursor + edge evidence
bbrain can-delete legacy_helper --json                 # safe deletion verdict (refuses stale/truncated snapshots)
bbrain query "http retry with backoff"                 # auto-indexes & auto-refreshes incrementally on HEAD/dirty/non-git changes
bbrain query --no-refresh "http retry with backoff"    # instant read-only snapshot (typically <50 ms on lightly loaded hosts, depending on workload) with honest fresh/stale tracking
bbrain dupes "Add HTTP retry with backoff"             # proof-backed verdict (not blind ALREADY_BUILT)
bbrain brief-edit parse_header                         # before you edit: location, rules, callers, tests, and the command that checks it
bbrain ask "how does login work?" --pack               # the answer plus the code to read, inside a token budget
bbrain trace discount_cents --direction both --json    # bidirectional cross-stack UI <-> API <-> service <-> SQL <-> queue <-> test trace
bbrain impact --base main --json                       # V10 changed-symbol cross-stack impact + reaching tests
bbrain investigate "retry backoff"                     # one brief: code, language-scoped callers, failures, tests, docs, gaps
bbrain trace parse_header --exceptions                 # language-scoped call tree + failure paths
bbrain verify T42 --diff --base main                   # explicit --base REF (alias: `bbrain check`)
bbrain web                                             # the same as a page on 127.0.0.1
bbrain status                                          # read-only index summary, provenance, staleness & counts
bbrain index --todos-dir ~/path/to/todo-docs           # optional external Markdown cards (YAML frontmatter)
```

The default index lives at `~/.cache/bbrain/REPO-HASH.db`. Linked worktrees share that committed index plus an immutable content-addressed blob cache (`REPO-HASH.db.blobs.db`) and keep uncommitted edits/untracked files isolated in per-worktree overlays (`REPO-HASH.db.wt-HASH.overlay.db`). Parallel linked worktrees on the same commit update only their own overlays without locking or rebuilding the shared index. Use an explicit `--db` to retain multiple checkouts together.

On the first `ask`, `map`, `query`, or `dupes`, bbrain builds a missing index and reports `auto_indexed` and `auto_index_ms` (`lock_state: "refreshed"`). On subsequent calls, `ask`, `map`, `list`, `query`, `callers`, `trace`, `impact`, and `can-delete` automatically refresh incrementally whenever `HEAD` or the working tree changed (reporting `fresh`, `refreshed_in_ms`, and `files_updated` while coalescing concurrent `.bidx` syncs via a bounded-wait lock and wall-clock watchdog). Pass `--no-refresh` for a guaranteed instant read-only snapshot (`lock_state: "snapshot"`, plus `head_rev`, `index_age_ms`, `dirty_files_present`, `index_sources`, and `omissions` on `query`/`dupes`), or `--no-auto-index` to get exit 2 and a build command instead. Readers retry transient contention with jittered sleeps and never block on concurrent WAL writers.

**Flagship synthesis, repo inventory & progressive drill-down (`bbrain ask`, `bbrain list`, `bbrain map` / `bbrain onboard`):**
- `bbrain list <kind>` (`routes`, `tables`, `cli`, `auth`, `env`, `jobs`, `tests`, plus `--missing-auth`, `--target NAME`, `--focus PATH`, `--max N` [1–500, default 50], `--cursor TOKEN`, `--repo-filter NAME`, `--no-refresh`, `--json`) enumerates structured repo inventories with exact `total`/`returned`/`truncated`/`next_cursor` and `frameworks_scanned[]` transparency: full mounted FastAPI/Flask/Express routes (multi-line `APIRouter`, `include_router`, empty `@router.get("")`, Express `app.use`, handler/router/middleware auth guards), deduplicated SQL/SQLAlchemy tables + migrations + readers/writers, `argparse`/`click`/`Typer`/`package.json`/Blood CLI commands and flags, auth guards + unprotected routes, source-only env vars (never `.env` values), Celery/cron/lifespan/webhook jobs, and direct vs. indirect test coverage.
- `bbrain ask "<question>"` (optional `--max N` [default 6], `--depth 1..8`, `--budget-lines N`, `--todos-dir DIR`, `--repo-filter NAME`, `--no-refresh`, `--no-auto-index`, `--json`) prints an explicit `confidence: high | medium | low` header, routes broad inventory questions (`"where are all the API routes?"`, `"which routes are missing auth?"`) directly to the native inventory engine, locks the headline and follow-ups to the exact target symbol (deduplicated), draws ONE connected end-to-end ASCII flow diagram, and bails out bluntly with 1-hop `bcode search` / `bbrain list` pivots whenever a symbol or feature is missing. Asking `"onboard me to this repo"` synthesizes a full onboarding map automatically.
- `bbrain map` (alias `bbrain onboard`, optional `--focus PATH`, `--depth 1..6`, `--max N` [default 8, up to 200], `--budget-lines N`, `--repo-filter NAME`, `--no-refresh`, `--no-auto-index`, `--json`) builds an instant polyglot architecture map: language breakdown, ASCII stack diagram, subsystems, call-graph centrality hubs (counted per class and language, so two methods named `save` keep separate callers, and a call that fits several definitions counts for none), public entrypoints/routes/tables (reporting `total_entrypoints`, `truncated`, and `index_truncated` when capped or incomplete), multi-commit Git churn hotspots, test suites, key invariants, and tailored `Explore deeper:` drill-down commands.
- Every primary command (`ask`, `map`, `list`, `query`, `callers`, `trace`, `impact`, `can-delete`) emits contextual `Explore deeper:` commands in text output and `follow_ups[]` in `--json` (preserving shell-quoted `--repo`/`--db` and omitting `HEAD~1` in single-commit repos), mixing `bbrain` and `bcode read`/`bcode search` next steps.

**Upgrading to 2.0.0** `bbrain 2.0.0` syncs the V06 shared Pure-Blood codebase index (`bsafe.index` committed `snapshot.bidx` + per-worktree `wt-<hash>.overlay.bidx` under `<git-common-dir>/blood-index/v1/`, or beside `--db` outside Git) on every `index`, `watch --once` and automatic incremental refresh so `bbrain`, `bcode`, `bedit`, `bsynth`, `blint`, and `btest` share the exact same lock-free snapshot (typically `< 50 ms` warm on lightly loaded hosts, depending on workload) while keeping linked worktree edits isolated, canonicalizing subdirectory `--repo` calls to the Git root, and never persisting truncated snapshots or returning `SAFE_TO_DELETE` on truncated indexes (`TRUNCATED_INDEX`). New commands: `bbrain ask`, `bbrain list`, `bbrain map` / `bbrain onboard`, `bbrain callers`, `bbrain can-delete`, bidirectional cross-stack `bbrain trace`, and `bbrain impact --base <ref>`.

### Before and after an edit

- `bbrain brief-edit <symbol>` (`--repo`, `--db`, `--no-refresh`, `--json`) answers in fewer than 60 lines: where the symbol is, its signature, the rules its documentation states, its callers, the tests that reach it, and the command that checks the edit: `btest` with those test files for Python, `btest run --vitest` or `--blood-pkg` for TypeScript and Blood, `go test` or `cargo test` for the package. A name with several definitions lists them instead of picking one. Of several in one Python file, the one that callers get comes first.
- `--pack` on `ask`, `impact` and `investigate` adds the source to read: exact line ranges of the definition, its callers and its tests, each once. A definition slice starts at the first decorator and ends with the function. Each test has a badge, `RUNTIME_PASS`, `STATIC_ONLY` or `NOT_PROVEN`, and names the definition that it proves, for example `[RUNTIME_PASS] of src/billing.py:3`. A definition has `RUNTIME_PASS` only when a recorded run executed exactly that one. `--budget-tokens N` (200 to 50000, default 2400) bounds it. The tokens are an estimate. What does not fit is named, and secrets are masked.
- From 3 callers on, the `Explore deeper:` commands also give `bedit rename-symbol` and `bedit propagate-param`, always with `--dry-run`.

### MCP

Run `bbrain mcp` to use the current repository or supply `repo` per call (`bbrain mcp` speaks JSON-RPC 2.0 on stdio and rejects `--json` with exit `2`). Default indexes auto-create when missing, and both default and existing explicit `db` + `repo` indexes refresh automatically when stale (including Git HEAD moves, dirty worktree edits, and non-Git same-size edits) unless `"no_refresh": true` is passed (which returns `fresh: false` when disk drifted). Explicit database paths are not auto-created: a `db` that is missing or damaged is an error (`"isError": true`) in every tool. `bbrain_map` still renders from `.bidx` alone when there is no index file and you pass no `db`. Tools support `repo_filter`, `no_refresh`, and `base` (explicit Git base ref, never hardcoded to `main`). A `repo_filter` that names no indexed repository is an error that lists the available ones. Use `"format":"text"` for a compact card. JSON is the default, except for `bbrain_investigate`, which answers in text. Only repositories with hits contribute SHAs.

- `bbrain_ask`: `question` (required), `todos_dirs`, `max_results`, `depth` (1–8), `max_lines`, `pack`, `budget_tokens`, `no_refresh`, `format`.
- `bbrain_brief_edit`: `symbol` (required), `no_refresh`, `format`.
- `bbrain_map`: `focus`, `depth` (1–6), `max_items` (default 8, up to 200), `max_lines`, `no_refresh`, `format`.
- `bbrain_list`: `kind` (`routes`, `tables`, `cli`, `auth`, `env`, `jobs`, `tests`, required), `missing_auth`, `target`, `focus`, `max` (1–500), `cursor`, `no_refresh`, `format`.
- `bbrain_query`: `query`, `have`, `want`, `todos_dirs`, `no_refresh`, `base`, `max_results`.
- `bbrain_dupes`: `title` (required), `exclude`, `todos_dirs`, `no_refresh`, `base`, `max_results`.
- `bbrain_investigate`: `action` (`investigate`, `impact`, `trace`, `verify`), `target`, `exceptions`, `diff`, `base`, `cross_language`, `pack`, `budget_tokens`, `no_refresh`.
- `bbrain_callers`: `symbol` (required), `lang`, `path`, `depth` (1–5), `limit` (1–500), `cursor` (`bcur_v1_...`).
- `bbrain_can_delete`: `symbol` (required).
- `bbrain_trace`: `target` (required), `direction` (`both`, `up`, `down`), `depth` (1–8), `max_hops` (1–5000), `cursor` (`bcur_v1_...`).
- `bbrain_impact`: `base`, `limit` (1–500), `cursor` (`bcur_v1_...`), `pack`, `budget_tokens`.
- `bbrain_status`: `repo`, `repo_filter`, `db`, `format`. Reports `as_of_sha`, `head_rev`, `stale`, `index_age_s`, the dirty file counts of the last refresh, and symbol and file totals. It never indexes or refreshes, and the totals cover the whole index.

The server reads newline-delimited JSON, or frames with a `Content-Length` header (`Content-Type` may come before or after it). A request `id` must be a string, a number or `null`. Any other type gets error `-32600`.

### Proof-backed verdicts & dynamic-dispatch caveat

Every `query`, `dupes`, and `investigate`/`verify` JSON response includes a `verdict`, its `verdict_evidence`, and how it was proven: `proof_tier` (`runtime`, `static`, `symbol_only`, `conflict` or `none`), `runtime_verified`, `runtime_witness` and `runtime_witness_stale`. All four commands use the same ladder:

| Verdict | Proof required |
|---|---|
| `VERIFIED_PRESENT` | The symbol ran. Either `btest` recorded a passing test that executed it, and both files still have the same hash (a 32-hex prefix, the first 16 bytes of the SHA-256), or a person recorded a verification in `bbrain web` and the body has not changed since |
| `STATICALLY_REACHED` | A test calls the symbol on a path that bbrain can prove from the source. Nothing ran. Run `btest` to get `VERIFIED_PRESENT` |
| `PARTIAL_OR_UNPROVEN` | A symbol, commit, document or todo matches, but no test provably reaches it, a test replaces it with a mock (`mocked_target_caveat`), or dynamic dispatch hides the callers (`dynamic_dispatch_caveat`: `getattr`, `importlib`, `eval`, `Reflect`, registry tables) |
| `CONTRADICTORY` | Conflicting records/todos (e.g., open vs. done, or superseded/reverted/excluded/flag-OFF conflicting with live code or active veto) |
| `NOT_FOUND` | No matching implementation symbol, todo, spec, or commit |

**Runtime proof.** `btest` writes what each passing test executed to `<git-common-dir>/blood-index/v1/witnesses.sqlite`, or beside `--db` outside Git. bbrain only reads that file. One changed byte in the test or in the code ends the proof at once (`runtime_witness_stale: true`).

A run counts for the exact function that ran: the file, the full name (`target`, `Store.save`) and the line must agree. A run of `factory.<locals>.target` says nothing about `target`. When a Python file defines `target` twice, the last one is the answer, and a run of the first does not prove it. A definition in dead code, such as behind `if False:`, replaces nothing. When only a run decides between two definitions, such as behind `if PY3:`, the one that ran is the answer, and without a run the last one is. All commands cite the same line. Rows from an older `btest` have no line, so they count only when the name is unique in the file. A run also counts only for the checkout that it ran in: two folders that share one `witnesses.sqlite`, or two linked worktrees, never lend each other a proof.

Without the file, or behind a lock that lasts longer than 250 ms, the static proof answers.

**Static proof.** The analyzer reads the test as tokens and follows calls in Python, TypeScript/JavaScript, Blood, Go and Rust. It fails closed: what it cannot decide is not a proof. These never count: a name that is only mentioned (`callable(f)`), comments and strings, code after `return` or a skip, constant-false branches and empty loops, skipped or ignored tests, tests that are off through `__test__ = False` or `#[cfg(any())]`, closures and helpers that nothing calls, a name that is shadowed or bound again, and a method on a receiver of unknown class. Integer arithmetic, bits and shifts (`1 & 0`), comparisons, `(name := value)`, `match` on a constant and local names with one constant value count as constant. Powers (`**`) and arithmetic on fractions stay unknown, and an unknown condition never makes code dead. A store into `globals()` or `sys.modules[__name__]` replaces the symbol like a mock does. A real call can therefore stay `PARTIAL_OR_UNPROVEN` until `btest` runs it.

**Scope.** `coverage.requested_scope` and `coverage.effective_scope` name what was searched, and `coverage.scope_kind` says why:

| `scope_kind` | Scope text | When |
|---|---|---|
| `single_repo` | `service` | The index holds one repository |
| `all_indexed_repos` | `all_indexed_repos (2: api, service)` | The index holds several, and no `--repo-filter` was given. The text lists 20 names at most |
| `repo_filter` | `service` | `--repo-filter service` |
| `index` | `index` | The index holds no repository, only cards or decisions |

`--repo` does not narrow a search. It names the checkout that evidence is read from. `coverage.scanned` counts the files of the whole index, also with a filter.

### What each query status proves

| Status | What bbrain found |
|---|---|
| `ALREADY_BUILT` | A done card, a merged commit or a document that describes the behavior. For a ticket alone, its done card |
| `CODE_FOUND` | Code of a merged commit that names the ticket, but no record that the ticket is done |
| `SYMBOLS_FOUND` | A function or type with this name. Nothing says what works, unless the summary adds "runtime verified by passing btest witness" |
| `IN_FLIGHT` | An open card |
| `PARTIAL`, `GAP` | Only a part, only a mention, or nothing |

The reverted, removed, replaced and refused states stay as they were. For more than one clause, the weakest one decides.

### Reading query results

A bug report such as `scanner crashes on multiline attributes` can match an existing feature. In that case, the answer is `PARTIAL`. The affected clause has state `partial`, and the first warning has kind `verify_fix`. Follow the original file and line citations in `already_built` or `related` to check whether the fix is present. A question such as `what happens when the scanner crashes?` still checks the existing behavior. No index rebuild is needed for this change.

An `EXCLUDED` clause needs a direct match for a distinctive query term in a refusal. A heading or an engineering checklist alone is insufficient. A specific refusal in a README or design document takes precedence over a helper with the same name. Questions about how a feature works or which restrictions it enforces can return a caveat in `warnings`. Check individual clauses for mixed answers. A `GAP` means the index did not establish the requested behavior.

Parentheses keep lists together. Search for `10000`, `10,000` or `10_000` interchangeably. Refresh older indexes with `bbrain index --full` using your usual repository and database options.

Framing words and common technical synonyms such as `folder` and `directory` can help a match. For a positive query, the top production result can also clear a gap at a score of 24 or more if it covers at least 60% of the distinctive terms. This rule requires named products, flags and feature identifiers to match. A shared verb alone cannot establish a refusal. Exit codes can describe normal behavior.

Language, stack and overview queries can use the repository profile. For behavior questions, inspect the cited source or documentation. Production answers omit test helpers from `backed_by_path`. Retirement evidence must refer to the target.

## What it answers

```console
$ bbrain query "http retry and circuit breaker"
STATUS: PARTIAL (foundation "http retry" exists; "circuit breaker" not found) [as_of_sha: b3ce870, indexed 5m ago, 0.61 ms]

ALREADY BUILT (reusable):
- b3ce870 [COMMIT] "Add HTTP retry with backoff (T12)" -> src/http_retry.py
- T12 [DONE] "HTTP retry with backoff" -> todo.md:3
- retry_with_backoff [SYMBOL] "def retry_with_backoff" -> src/http_retry.py:1
- parse_retry_after [SYMBOL] "def parse_retry_after" -> src/http_retry.py:4

GAP (not found in todos, commits, or code):
- "circuit breaker" (no matching symbol, spec, or merged commit)
```

Each part of the question gets its own answer, and every hit names a todo, a commit or a file and line. Every answer shows how old the index is (`index_age_s` in JSON).

**Indexed:** names, signatures, full multi-line doc comments/docstrings, top-level `const`/`type` declarations (including tuple-unpacked constants and numeric unit aliases), and generic CLI flags/env vars/enum literals/qualified calls/dotfiles from Python, Blood, TypeScript, JavaScript, C, C++, Rust, Go, shell scripts, and extensionless shebang commands; repository Markdown documentation (`README.md`, `AGENTS.md`, `CLAUDE.md`, `DESIGN.md`, `PLAN.md`, `STATUS.md`, `BENCHMARKS.md`, `SKILL.md`, `docs/**/*.md`) split into paragraph/bullet sub-chunks with sentence-level negation/polarity analysis and limitation-section tagging; synthetic `repo_profile` manifests (including nested manifests & shebang scripts) & language breakdown; `.toml`/`.yaml` policy stanzas (tagging `[[tests]]` separately from production rules); every Git commit (subject, body, and `--name-status` touched/deleted files); opt-in feature flags (with opt-out kill switches such as `*_OFF` / `*_NO_*` / `NO_*` correctly marked `shipped & ON`); and todos, decisions, vetoes and memory records that you name with a flag. **Not indexed:** arbitrary prose inside function bodies, files over 1 MiB, secret files, hidden and dependency directories. Use `grep` for those.

## Investigate before you change it

```sh
bbrain investigate T42                 # or a topic: "retry backoff"
bbrain impact parse_header             # who calls it, and which tests reach it
bbrain trace parse_header --exceptions # what it calls, what can fail, who handles that
bbrain verify T42 --diff               # how much is proven, and what your change leaves untested
```

Each command answers in one text of at most about 4 KB: symbols and files, callers and callees, failure paths, similar code, tests, documents, contradictions and what is missing. `--json` gives the same as data. The highest tier is the claim, and it never says more than the evidence:

| Tier | Evidence |
|---|---|
| `SYMBOLS_FOUND` | Matching code exists |
| `IMPLEMENTED` | The records confirm the behavior too |
| `TESTED` | A test reaches the code by static calls. bbrain does not run tests |
| `VERIFIED` | `btest` recorded a passing test that ran it, and both files are unchanged. Or a person recorded a verification in `bbrain web`, and those function bodies have not changed since |

The call graph comes from the current files, not from a compiler. It matches calls by name, so dynamic calls are missing and equal names can mix. Very common method names are left out. The brief scan stops at 8,000 files or 48 MiB, and the brief then says so. Bidirectional `bbrain trace` visits all direct caller files without a 180-file cutoff and paginates up to a 50,000-hop ceiling, always reporting `truncated: true` whenever any ceiling or scope limit omits hops or files.

## The local page

`bbrain web` opens the index in a browser: live search, the briefs above, a call graph, the history of each file with before and after, a button that copies the compact brief, and notes. Notes hold your corrections and verifications. They live in `INDEX.db.notes.db` beside the index, so a rebuild keeps them.

The server listens on `127.0.0.1` only, refuses requests from other sites, and loads nothing from another host. Every program and user on the same machine can open the port. `--readonly` turns off notes and all writes. `--port N` fixes the port.

```sh
bbrain export-site --out site                 # the current repository
bbrain export-site --db all.db --out site     # every repository in that index
```

`export-site` writes a static, searchable copy for any web host. It holds symbols, calls, failure sites, commits and document sections of the committed files at HEAD. Files with uncommitted changes, cards, decisions, vetoes, memory records and notes stay out. The site holds no diffs. Each repository has its own call graph.

The web diff endpoint returns HTTP 403 for files under `.ssh`, `.aws`, `.gnupg` and `.kube` at any depth. Both slash styles work. The export omits these paths and skips commits with no publishable files. A mixed commit lists only its public files. Diffs and exports mask known secret formats, including `aws_secret_access_key`, `api_key` and `secret_key` assignments with spaces or tabs around `=` or `:`. Exports also mask home directories and email addresses. Review the exported data before publishing.

## Refresh and query a workspace

```sh
bbrain index --db brain.db --workspace-config workspace.toml --json
bbrain query --db brain.db "retry queue" --json
bbrain query --db brain.db "retry queue" --repo-filter service --json
```

```toml
jsonl = ["notes.jsonl"]
todos_dirs = ["~/notes/todo-docs"]
[[repos]]
path = "packages/api"
name = "service"
[[repos]]
path = "packages/worker"
```

JSON accepts the same fields, for example `{"repos":[{"path":"packages/api","name":"service"},{"path":"packages/worker"}],"todos_dirs":["~/notes/todo-docs"],"jsonl":["notes.jsonl"]}`. Relative paths start at the config directory. Leading `~/` uses the current home directory. The TOML reader accepts one assignment per line, double-quoted paths and single-line arrays for `jsonl` and `todos_dirs`. A repo name defaults to its directory name.

A clean, attached Git checkout records its source SHA separately from the commit cursor in the database. A repeat index skips the walk at the same SHA. A fast-forward refresh reads the changed paths and new commits and retires deleted symbols. Dirty, detached and rewritten trees fall back to a walk. Use `--full` to reparse all sources and rebuild history for the selected repos. With a nonzero `--max-commits`, a changed history window is rebuilt. Index JSON reports `incremental` and `files_reindexed` for source files. JSONL inputs are upserted separately.

Each index pass and watch batch reads history through the exact commit it records. Commits that arrive later are picked up on the next pass. An unborn branch has no commit cursor. If an older index already contains duplicate commits, run `bbrain index --full` with the same sources to rebuild it.

Query JSON always has a top-level `warnings` array. A `verify_fix` warning takes one slot when needed. Matching trap, veto, hold and regression entries follow in score order. Each indexed warning must match every query word or pass the same relevance bar as decisions. The cap is `--max` with a minimum of 10. `warnings_omitted` counts the rest. The array survives `GAP` and `ALREADY_BUILT`. Supply records with `--jsonl`, `--vetoes` or `--decisions`. A warning alone does not establish that a feature shipped.

## Search benchmarks

Median of 250 runs on an Apple M5, process start included. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="Find a feature in 2,478 files: bbrain 6.1 ms, ripgrep 40 ms, git log 49 ms. Peak memory: bbrain 10.8 MiB, ripgrep 9.4 MiB, git log 36 MiB." width="760">
</picture>
<!-- end picture -->

bbrain is faster because it reads an index, and the other two do not need one. Building it took 6.6 s and 107 MB of disk here; refreshing it with nothing changed took 0.26 s. ripgrep used less memory, and it finds any text, where bbrain does not look inside function bodies. [All measurements and limitations](docs/numbers.md)

## Mega-repo & stress benchmarks

Tested offline on an Apple Silicon Mac (release binary, zero network, zero GPU) against real open-source mega-repos and live concurrent WAL load:

| Workload | Indexed Scale | Cold Index | `query` (`p50` / `p95`) | `dupes` (`p50`) | Query Peak RSS |
|---|---|---|---:|---:|---:|
| **`torvalds/linux`** (`~35M` LOC) | **1,001,463 items** (`72,527` files, `11.49M` postings) | `83.26 s` · `179 MB` RSS | **`3.19 ms`** / `5.94 ms` | **`0.85 ms`** | **`12.16 MB`** |
| **`microsoft/vscode`** (`174k+` commits) | **310,471 items** (`174,335` commits + `136,136` symbols) | `34.61 s` *(warm git refresh: **`1.12 ms`**)* | **`5.91 ms`** / `9.46 ms` | **`4.91 ms`** | **`18.64 MB`** |
| **9-repo multi-repo DB** | **89,970 items** (`12,706` commits + `77,260` symbols) | `12.51 s` | **`1.30 ms`** global · **`2.80 ms`** `--repo-filter` | **`1.25 ms`** | **`11.09 MB`** |
| **600-process WAL storm** | `450` `query` + `150` `dupes` during `40` live `watch` writes | — | **`0.95 ms`** / `9.08 ms` (**`0`** `SQLITE_BUSY` errors) | — | — |
| **500-call MCP hammer** | `400` valid + `100` malformed/missing-DB + `BBRAIN_OFF=1` | — | **`0.35 ms`** / `0.43 ms` (**`0`** crashes) | — | — |

A historical commit with no matching live symbol returns `REMOVED` when its code files are gone, when a newer retirement commit (`drop`/`retire`/`remove`) supersedes an earlier add commit, or when some files are gone and none of the others defines the queried name. The clause records `deleted from HEAD` or `retired / removed` and the former commit. If files are gone but it is unproven which one held the feature (a plain-language query, or the name is still mentioned somewhere), the status is `PARTIAL_REMOVED`. Features explicitly refused in limitation docs or refusal helpers return `EXCLUDED`, and universal claims (`100%`, `without any ... fallback`) contradicted by fallback/scoping cues return `CONTRADICTED` with a warning. Explicit reverts retain `REVERTED`.

Run `blood check`, `blood lint` and `blood test` (240 tests). Build the release and run `./bbrain torture-check --all` (93 checks). See [STATUS.md](STATUS.md) for coverage and query timings.

## Build

```sh
blood check && blood lint && blood test   # needs Blood 0.0.30
blood build --release -o bbrain           # makes one native binary
```

Index one or more repos, keep the DB fresh automatically, query or expose via MCP:

```sh
./bbrain index --db brain.db --repo . --repo ../other-repo --todos-dir todos --decisions decisions.md
./bbrain query --db brain.db "is http retry built and do we have circuit breaker?"
./bbrain dupes --db brain.db --title "Add HTTP retry with backoff"
./bbrain watch --db brain.db --repo .        # catches up first, then follows changes
./bbrain mcp --db brain.db
./bbrain torture-check --all
```

`--todos-dir`, `--decisions`, `--vetoes`, and `--repo-filter` are optional. Run `index` again after changes (or run `watch`); unchanged files are skipped automatically. Add `--json` to any CLI reporting command for scripts or agents (`bbrain mcp` speaks JSON-RPC 2.0 on stdio and rejects `--json` with exit `2`; `bbrain web` serves HTTP), and set `BBRAIN_OFF=1` to turn off the MCP tools. `bbrain COMMAND --help` lists the flags, an example and the exit codes.

Exit `0` is an answer, also when the answer is `GAP`. Exit `1` means that the output could not be written. Exit `2` is a wrong flag or value, a missing path or non-directory `--repo`, a missing index, or a database error; the message names the problem and the next command.

[How it works](DESIGN.md) · [Plan](PLAN.md) · [What works](STATUS.md)

## Local telemetry

`btelemetry` 0.4.0 appends a local JSON line with the tool, a known command
name, project directory name, elapsed time, peak RSS, stdout bytes written
by the CLI, estimated tokens and exit status. It records no arguments or
output content and sends nothing over the network.

MCP mode records one line per tool call. Each line uses a fixed label such as `mcp-query` and counts the complete framed reply. Timing excludes idle time between requests. Handshakes, notifications and server shutdown add no lines.

The log defaults to `$XDG_CACHE_HOME/bloodtools/telemetry.jsonl` or
`~/.cache/bloodtools/telemetry.jsonl`. Set `BLOODTOOLS_TELEMETRY_FILE` to
choose a file. Set `BLOODTOOLS_TELEMETRY=0` or `BLOODTOOLS_NO_TELEMETRY=1`
to disable recording, including in sensitive project directories.

## License

[MIT](LICENSE)
