# bbrain Architecture & Design

## Core Thesis

Give AI agents an **instant (`<5 ms`), 100% offline, local Blood `0.0.26+` memory & "Already Built vs. Gap" radar** that indexes todos (`open`/`doing`/`done`/`dropped`), specs, git commits, code symbols, and past decisions/vetoes into one fast `pkg/bsqlite` graph — working even inside network-disabled sandboxes and returning crisp, factual **Already Built vs. Missing Gap** briefs instead of binary blockers.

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

1. **Incremental Multi-Source Indexer (`index.blood`):**
   - Indexes read-only into one local `pkg/bsqlite` database with BM25/FTS + symbol/path trigram & token inverted index (plus optional SIMD vector scoring via `pkg/blas` in Slice 2):
     - **Todos & specs:** `todo` cards (`open`, `doing`, `done`, `dropped`) and markdown specs (`todo-docs/*.md`).
     - **Git history:** commit hashes, subjects, touched paths, and PR/todo ID references (`T<n>`, `#<n>`).
     - **Code symbols:** exported functions, structs, classes, CLI commands, and file paths across repos.
     - **Decisions & vetoes:** structured lessons/decisions/veto records extracted from docs and threads.
   - Incremental refresh via mtime/size/content hash (`<20 ms` incremental update).
2. **Sub-5ms Query & Gap Engine (`query.blood`):**
   - Splits multi-clause queries (e.g. `"X and Y"` or `--have X --want Y`) so each concept is checked independently against `done`/`code` vs `open` vs `missing`.
   - Returns concise human-readable card OR strict `--json` schema (`status`, `already_built`, `in_flight`, `gaps`, `decisions`, `latency_ms`).
3. **Zero-Friction Integration:**
   - CLI: `bbrain index`, `bbrain query`, `bbrain dupes` (drop-in `<5 ms` offline replacement for `todo add` dupe hints).
   - Thin MCP / fleet tool contract (`bbrain mcp` or direct CLI call from `agent-fleet`).
