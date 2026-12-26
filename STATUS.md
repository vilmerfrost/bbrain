# bbrain Status

- **Toolchain:** Blood `0.0.23` (`bsqlite` local storage)
- **Status:** **Slice 0 Complete** — Offline multi-source indexer (`bbrain index`), `<5 ms` Already-Built vs. Gap query engine (`bbrain query`), and offline duplicate/already-done detector (`bbrain dupes`) built, verified, and benchmarked.

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + git commits + code symbols + decisions) + `<5 ms` `query` / `dupes` | Done | `blood check`, `blood lint` (0 findings), `blood test` (6/6 passing), release binary `./bbrain` built |
| **Slice 1:** Hybrid semantic vectors (`pkg/blas`) + thread veto/decision ingestion | Next | Catches paraphrased duplicates & historical preferences |
| **Slice 2:** Live `pkg/watch` updater + `agent-fleet` `brain` tool + `todo add` hook | Planned | Instant `<5 ms` hook behind `BBRAIN_OFF=1` |

## Slice 0 Verification & Live Benchmark (Anonymized)

Benchmarked read-only against a large local multi-language repository + todo/spec/decision corpus (**3,540 files**, **71,615 indexed items**: 2,387 todos, 1,019 specs, 500 recent commits, 66,644 code symbols, 1,065 decisions; **46,818 unique terms**, **1,248,927 postings**):

| Metric | Result | Target |
|---|---|---|
| Cold full index | `8,731 ms` (1.25M postings) | One-time cold build |
| Warm incremental index (0 changes) | `409 ms` (3,540/3,540 files skipped, git skipped) | Fast refresh |
| `bbrain query` latency (20-query suite) | **p50 `3.45 ms`** / p95 `6.68 ms` (min `0.57 ms`) | `<5 ms` p50 |
| `bbrain dupes` latency (10-title suite) | **p50 `2.33 ms`** / p95 `3.26 ms` (min `0.90 ms`) | `<5 ms` p50 |
| Query peak RSS | `~11.3 MB` | `<30 MB` |
| Index DB size on disk | `134 MB` | Single local `bsqlite` file |
| Network requirement | `0` calls (compile-time effect-proven: `query`/`dupes` need only `std.sys.Fs`) | 100% offline / sandbox-safe |
