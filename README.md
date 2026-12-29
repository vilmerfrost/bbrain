<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bbrain" height="56">
</picture>

bbrain tells a coding agent what is already built, what is live (vs. reverted, retired, superseded, excluded, or behind a flag), and what is still a gap — before it builds the same thing twice. Written in [Blood](https://blood-lang.org), it indexes multi-repo code symbols (Python, Blood, TypeScript/JS, C/C++, Rust, Go, shell & shebang scripts), repository documentation, policy configs, full git history, todos, specs, and past decisions into one local SQLite file with hybrid lexical BM25 + offline `pkg/blas` semantic search, live `pkg/watch` auto-refresh, and a stdio MCP server — using **zero network calls**.

## Start

Inside a Git or Blood repository no setup or flag is needed:

```sh
bbrain query "http retry with backoff"       # auto-indexes on first query, then answers
bbrain dupes "Add HTTP retry with backoff"   # is there a todo or commit for this?
bbrain status                                # read-only index summary, staleness & counts
bbrain index                                 # optional explicit refresh after changes
```

The default index lives at `~/.cache/bbrain/REPO-HASH.db`. Linked worktrees share that file. It follows the last checkout indexed. Switching trees can rebuild the index. Use an explicit `--db` to retain multiple checkouts together.

On the first `query` or `dupes`, bbrain builds a missing or incomplete index and reports `auto_indexed` and `auto_index_ms`. Use `--no-auto-index` to get exit 2 and a build command instead. Readers see a complete database during rebuilds. Writers coordinate through a sibling lock file. Leave it in place.

Git scans include tracked files and non-ignored untracked files. Other directories use the filesystem walk. `watch` follows code, configuration, Markdown and extensionless scripts with a supported shebang. It reuses its write connection until the index file changes.

The CLI compares the stored Git heads with the indexed checkouts. `--repo-filter` scopes the check. A linked checkout can also report a different HEAD. Look for `[STALE: run bbrain index]` in text or `"stale":true` in JSON. Uncommitted edits do not move HEAD. Run `index` or use `watch` to include them.

**Upgrading to 1.6.5** Run `bbrain index --full` with all your sources. Older databases may retain unredacted text in stored rows or unused pages. A complete rebuild replaces the file.

### MCP

Run `bbrain mcp` to use the current repository or supply `repo` per call. Default indexes refresh when missing or stale. Explicit database paths stay under your control. Both tools support `repo_filter` and suggest a known name for a typo. Use `"format":"text"` for a compact card. JSON is the default. Only repositories with hits contribute SHAs.

`bbrain_query` accepts a question in `query`, existing capabilities in `have`, or requests in `want`. For example, `{"want":["retry with backoff"],"format":"text"}` works on its own. `bbrain_dupes` requires `title`.

### Reading query results in 1.6.5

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

## Refresh and query a workspace

```sh
bbrain index --db brain.db --workspace-config workspace.toml --json
bbrain query --db brain.db "retry queue" --json
bbrain query --db brain.db "retry queue" --repo-filter service --json
```

```toml
jsonl = ["notes.jsonl"]
[[repos]]
path = "packages/api"
name = "service"
[[repos]]
path = "packages/worker"
```

JSON accepts the same fields, for example `{"repos":[{"path":"packages/api","name":"service"},{"path":"packages/worker"}],"jsonl":["notes.jsonl"]}`. Relative paths start at the config directory. Leading `~/` uses the current home directory. The TOML reader accepts one assignment per line, double-quoted paths and a single-line JSONL array. A repo name defaults to its directory name.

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

Run `blood check`, `blood lint` and `blood test` (43 tests). Build the release and run `./bbrain torture-check --all` (44 checks). See [STATUS.md](STATUS.md) for coverage and query timings.

## Build

```sh
blood check && blood lint && blood test   # needs Blood 0.0.26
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

`--todos-dir`, `--decisions`, `--vetoes`, and `--repo-filter` are optional. Run `index` again after changes (or run `watch`); unchanged files are skipped automatically. Add `--json` to any command for scripts or agents, and set `BBRAIN_OFF=1` to turn off the MCP tools. `bbrain COMMAND --help` lists the flags, an example and the exit codes.

Exit `0` is an answer, also when the answer is `GAP`. Exit `1` means that the output could not be written. Exit `2` is a wrong flag or value, a missing path or index, or a database error; the message names the problem and the next command.

[How it works](DESIGN.md) · [Plan](PLAN.md) · [What works](STATUS.md)

## Local telemetry

`btelemetry` 0.1.0 appends a local JSON line with the tool, a known command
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
