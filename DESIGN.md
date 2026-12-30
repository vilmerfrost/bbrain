# bbrain Architecture & Design

## Core Thesis

Give AI agents an **instant (`<5 ms`), 100% offline, local Blood `0.0.28+` memory & "Already Built vs. Gap" radar** that indexes todos (`open`/`doing`/`done`/`dropped`), specs, git commits, code symbols, and past decisions/vetoes into one fast `pkg/bsqlite` graph — working even inside network-disabled sandboxes and returning crisp, factual **Already Built vs. Missing Gap** briefs instead of binary blockers.

---

## Why This Matters

- Existing online duplicate checks run *after* a todo is already created, take ~2s over HTTP, skip completely inside offline sandboxes, and miss `done` todos, merged commits, live code symbols, and past design vetoes.
- Agents repeatedly rebuild foundations that already exist, re-file duplicate todos, or re-propose approaches the user already rejected.
- `bbrain` fixes all of that locally in **`<5 ms`**, **`~20 MB` RAM**, zero network, and zero extra MCP Turn-0 bloat (designed to mount as one clean tool inside an existing fleet MCP + automatic `<5 ms` hook on `todo add`).

---

## Core Output Contract ("Already Built vs. Gap")

`bbrain` NEVER returns a blind "STOP, ALREADY BUILT" block. When asked about a feature or question (e.g., *"is X built, and do we have Y?"*), it returns a compact **10–15 line evidence card**:

```text
STATUS: PARTIAL (foundation X exists; Y not found)

ALREADY BUILT (reusable):
- T1842 [DONE, commit 9f2a1c] "X foundation" -> path/to/file.py:40-120
- Live symbols: fn_a(), fn_b()

OPEN / IN FLIGHT:
- T2310 [OPEN] "Related work Z" -> todo-docs/T2310.md

GAP (not found in todos, commits, or code):
- "Y" (no matching symbol, spec, or merged commit)

PAST DECISIONS / VETOES:
- Date / thread: explicit preference or veto matching this area
```

---

## Architecture

1. **Incremental Multi-Source Indexer (`index.blood`, `extract_docs.blood`, `signals.blood`):**
   - Indexes read-only into one local `pkg/bsqlite` database with BM25/FTS + symbol/path token inverted index + 64-dim `pkg/blas` L2 semantic vectors:
     - **Todos & specs:** `todo` cards (`open`, `doing`, `done`, `dropped`) and markdown specs (`todo-docs/*.md`).
     - **Repo documentation & manifests:** `README.md`, `AGENTS.md`, `CLAUDE.md`, `DESIGN.md`, `PLAN.md`, `STATUS.md`, `BENCHMARKS.md`, and `docs/**/*.md` chunked by `#`/`##`/`###` heading (preserving tables and tagging limitation sections as `doc|negative_constraint`), plus a synthetic `repo_profile` item summarizing package manifests and language breakdown, and `.toml`/`.yaml` policy config stanzas.
     - **Git history:** full commit hashes, subjects, bodies, `--name-status` touched/deleted paths, revert/re-land links, retirement commits, and PR/todo ID references (`T<n>`, `#<n>`).
     - **Code symbols:** functions, methods, classes, structs, enums, top-level `const`/`type` declarations (with numeric unit aliases), full multi-line doc comments/docstrings, `.sh`/extensionless shebang scripts, and bounded function-body sidecar tokens (CLI flags, `UPPER_SNAKE` env vars, dotfiles, pragmas, POSIX macros) across repos, respecting the secret fence.
     - **Feature-flag signals:** opt-in flag-off detection with inverted polarity for opt-out kill switches (`*_OFF`, `*_NO_*`, `NO_*`, `*_DISABLE*`, `SKIP_*`, `BYPASS_*`, `*_LOCK_*`) and symbol-local binding.
     - **Decisions & vetoes:** structured lessons/decisions/veto records extracted from docs and JSONL feeds.
   - Git scans use tracked and non-ignored files. Writers serialize across atomic cold builds and commit warm updates with their counts. `watch` reuses a connection until the file changes.
2. **Sub-5ms Query & Gap Engine (`query.blood`, `text.blood`, `clause_nlp.blood`, `semantic.blood`):**
   - Context-preserving clause splitting (preserving noun/flag lists, handling `"A or B"` disjunctions and `"it"` subject propagation), protected technical tokenization (`SQLite`, `HTTP/2`, `.env`, `-A`/`-B`/`-C`, non-inflating `snake_case`/`--flag` boosts), multi-symbol union coverage, production-first test down-weighting, calibrated concept-density semantic vectors, and round-robin per-clause quotas.
   - Truthful status classification: `ALREADY_BUILT`, `CODE_FOUND`, `SYMBOLS_FOUND`, `PARTIAL`, `IN_FLIGHT`, `GAP`, `REVERTED`, `REMOVED`, `PARTIAL_REMOVED`, `SUPERSEDED`, `FLAG_OFF`, `EXCLUDED`, and `CONTRADICTED` (universal/no-fallback claims qualified by scoping/fallback cues).
   - Returns concise human-readable evidence card with word-boundary query-centered snippets OR strict `--json` schema (`status`, `already_built`, `in_flight`, `related`, `gaps`, `decisions`, `warnings`, `auto_indexed`, `is_test`, `symbol_kind`, `backed_by_path`, `backed_by_line`, `best_related_score`, `latency_ms`).
3. **Zero-Friction Integration:**
   - CLI: `bbrain query` / `bbrain dupes` (auto-indexing on first run inside any repo or linked Git worktree, sharing one `~/.cache/bbrain/<main>-<hash12(git-common-dir)>.db`), `bbrain index`, `bbrain watch`, `bbrain mcp`, `bbrain torture-check --all`.
   - Thin MCP / stdio tool contract (`bbrain mcp` with per-call `repo` / cwd `git-common-dir` resolution and refresh on missing or stale default indexes, compact text or JSON cards, explicit `--db` honored verbatim, and `BBRAIN_OFF=1` fail-open switch).
4. **Investigation (`codegraph.blood`, `investigate.blood`, `brief_text.blood`, `confidence.blood`, `notes.blood`):**
   - Builds a call graph from the current files for each question, joins it with the ranked records, and writes one brief with a tier. A claim never exceeds its evidence, and a person's verification expires when the function bodies change.
5. **Local page and public copy (`web.blood`, `web_assets.blood`, `export_site.blood`):**
   - One poll loop serves the page on `127.0.0.1`. It refuses foreign `Host` and `Origin` headers and loads nothing from another host. `export-site` writes the same page with JSON files made from committed files only.
