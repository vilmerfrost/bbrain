# bbrain Status

- **Toolchain:** Blood `0.0.23`
- **Status:** Bootstrapped — ready for **Slice 0 (Offline Indexer & `<5 ms` Already-Built/Gap Query Engine)**

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** Offline `bsqlite` indexer (todos + specs + git commits + code symbols + decisions) + `<5 ms` `query` / `dupes` | Next | Works inside offline sandboxes; returns Already-Built vs. Gap cards |
| **Slice 1:** Hybrid semantic vectors (`pkg/blas`) + thread veto/decision ingestion | Planned | Catches paraphrased duplicates & historical preferences |
| **Slice 2:** Live `pkg/watch` updater + `agent-fleet` `brain` tool + `todo add` hook | Planned | Instant `<5 ms` hook behind `BBRAIN_OFF=1` |
