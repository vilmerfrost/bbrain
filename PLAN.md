# bbrain — Master Execution Plan (Slice 0 -> Slice 2)

> **Purpose:** Self-contained, agent-executable build plan for `bbrain` so any fresh session can pick up the next slice immediately.
>
> **Companion docs:** [DESIGN.md](DESIGN.md) · [STATUS.md](STATUS.md)

---

## Non-Negotiable Rules (Every Slice)
1. **100% offline & sandbox-safe:** Zero network calls required for indexing or querying; works identically inside network-disabled sandboxes.
2. **Evidence, never guesswork:** Every hit must cite a real todo ID, file path + line, commit SHA, or decision record; never hallucinate matches.
3. **Already-Built vs. Gap clarity:** Multi-part queries ("is X built and do we have Y?") must report X and Y separately so agents know what foundation to reuse and what gap to build.
4. **Blazing fast & tiny compute:** Target `<5 ms` p50 query time and `<30 MB` RSS.
5. **Public-repo hygiene:** Zero private client names, hostnames, secrets, or personal absolute paths committed to the repo.

---

## Slice 0 — Offline Multi-Source Indexer & `<5 ms` Already-Built/Gap Query Engine (NEXT)
**Goal:** Build `bbrain index`, `bbrain query`, and `bbrain dupes` in Blood `0.0.23` backed by `pkg/bsqlite`, indexing todos (open/doing/done/dropped + markdown specs), git commit history, and code symbols into one local DB, and prove `<5 ms` query speed on a real multi-thousand-todo/file repo (read-only).

### 0.1 `bsqlite` Index Schema & Incremental Scanner (`index.blood`)
- Store documents in local `pkg/bsqlite` (`items` table: `kind` = `todo_open|todo_doing|todo_done|todo_dropped|spec|commit|symbol|decision`, `ref_id`, `repo`, `title`, `path`, `line`, `status`, `tokens`, `mtime`, `hash`; plus normalized term-frequency inverted index for fast BM25 ranking in pure Blood/SQLite).
- Parsers:
  - **Markdown/TSV/JSON todo & spec loader** (`--todos-dir PATH`, supports standard todo markdown cards & `todo-docs/T*.md` specs, extracting ID `T<n>`, status, title, summary).
  - **Git history loader** (`--repo PATH`, recent N commits with SHA, subject, date, touched files, referenced `T<n>` IDs).
  - **Code symbol loader** (`--repo PATH`, lightweight fast scanner for Python `.py`, Blood `.blood`, TS/JS `.ts`/`.tsx`/`.js` function/class/struct definitions with exact file:line).
  - **Decisions/lessons loader** (`--decisions PATH`, markdown headings/bullets from lessons/decisions files).
- Incremental re-indexing: skip unchanged files by `(path, mtime, size)` so warm refreshes finish in milliseconds.

### 0.2 `<5 ms` Query, Gap Analyzer & Offline Dupe Hint (`query.blood`)
- `bbrain query [--db PATH] "<text>" [--budget-lines 20] [--json]`:
  - Tokenizes & scores all indexed sources with BM25 + exact symbol/ID boosts + status grouping (`already_built`, `in_flight`, `decisions`).
  - Clause/concept splitter: splits compound prompts (`and`, `+`, `,`, `?`, `vs`) to highlight which requested concepts matched existing foundations (`ALREADY BUILT`) vs which had no strong hits (`GAP`).
  - Prints the compact 10–15 line "Already Built vs. Gap" card + exact latency in `ms`.
- `bbrain dupes [--db PATH] --title "..." [--exclude T<n>] [--max 3] [--json]`:
  - Drop-in `<5 ms` offline duplicate & already-done detector for `todo add` (checks `open`, `doing`, AND `done` todos + merged commits!).

### 0.3 Verification & Live Benchmark
- Thorough unit tests (`brain_tests.blood`) with synthetic todos (open/doing/done), commits, symbols, and decisions verifying: exact ranking, incremental skip, partial-match "X exists, Y is a gap" splitting, `dupes` matching `done` cards too, `--json` round-trip, and zero network requirement.
- `blood check`, `blood lint`, `blood test`, `blood build --release -o ./bbrain`.
- Benchmark live (read-only!) against real local repo + todos: report cold index `ms`, warm index `ms`, query `ms` (p50/p95), DB size, and peak RSS in `STATUS.md` (anonymized, public-safe).

---

## Slice 1 — Semantic Vectors (`pkg/blas` / Local Embeddings) + Thread/Veto Ingestion
- Add compact semantic vector search alongside BM25 (hybrid lexical + semantic scoring) using Blood `pkg/blas` (Apple Accelerate SIMD) so paraphrased ideas match even with zero shared keywords.
- Ingest structured decisions/vetoes from historical session summaries read-only.

---

## Slice 2 — Live Watcher Daemon + `agent-fleet` / `todo` Integration
- Add `pkg/watch` background incremental updater (`<20 MB` RAM).
- Expose `bbrain mcp` / `agent-fleet` `brain(query)` action + wire `<5 ms` offline `bbrain dupes` into `todo add` behind `BBRAIN_OFF=1`.
