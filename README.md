<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bbrain" height="56">
</picture>

bbrain tells a coding agent what is already built and what is missing, before it builds the same thing twice. It is written in [Blood](https://blood-lang.org), keeps todos, specs, commits, code symbols and past decisions in one local file, and never uses the network.

Early work: `index`, `query` and `dupes` work. It matches words, not meaning, so "nothing found" is a hint and not proof.

## What it answers

```console
$ bbrain query --db brain.db "http retry and circuit breaker"
STATUS: PARTIAL (foundation "http retry" exists; "circuit breaker" not found) [0.61 ms]

ALREADY BUILT (reusable):
- b3ce870 [COMMIT] "Add HTTP retry with backoff (T12)" -> src/http_retry.py
- T12 [DONE] "HTTP retry with backoff" -> todo.md:3
- retry_with_backoff [SYMBOL] "def retry_with_backoff" -> src/http_retry.py:1
- parse_retry_after [SYMBOL] "def parse_retry_after" -> src/http_retry.py:4

GAP (not found in todos, commits, or code):
- "circuit breaker" (no matching symbol, spec, or merged commit)
```

Each part of the question gets its own answer, and every hit names a todo, a commit or a file and line.

## Search benchmarks

Median of 250 runs on an Apple M5, process start included. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="Find a feature in 2,478 files: bbrain 6.1 ms, ripgrep 40 ms, git log 49 ms. Peak memory: bbrain 10.8 MiB, ripgrep 9.4 MiB, git log 36 MiB." width="760">
</picture>
<!-- end picture -->

bbrain is faster because it reads an index, and the other two do not need one. Building it took 6.6 s and 107 MB of disk here; refreshing it with nothing changed took 0.26 s. ripgrep used less memory, and it finds any text, where bbrain does not look inside function bodies. [All measurements and limitations](docs/numbers.md)

## Build

```sh
blood check && blood test           # needs Blood 0.0.23
blood build --release -o bbrain     # makes one native binary
```

Then index a project and ask:

```sh
./bbrain index --db brain.db --repo . --todos-dir todos --decisions decisions.md
./bbrain query --db brain.db --have "http retry" --want "circuit breaker"
./bbrain dupes --db brain.db --title "Add HTTP retry with backoff"
```

`--todos-dir` and `--decisions` are optional. Run `index` again after changes; it skips files that stayed the same. Add `--json` to any command for a script or an agent.

[How it works](DESIGN.md) · [Plan](PLAN.md) · [What works](STATUS.md)

## License

[MIT](LICENSE)
