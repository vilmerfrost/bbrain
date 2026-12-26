# bbrain

**Offline `<5 ms` local agent memory & "Already Built vs. Gap" radar, written in Blood.**

`bbrain` indexes todos (open, doing, done, dropped), specs, git commits, code symbols, and past decisions into one local `bsqlite` database so any AI agent — even inside an offline sandbox — knows in milliseconds what already exists, what is in flight, what was previously rejected, and what is genuinely missing.

See [DESIGN.md](DESIGN.md), [PLAN.md](PLAN.md), and [STATUS.md](STATUS.md).
