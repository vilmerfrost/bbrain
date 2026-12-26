# Measurements

Taken on December 26, 2026 with bbrain at commit `fd7d9b2`, built with Blood 0.0.23, against ripgrep 16.0.0 and git 2.98.0. The machine was an Apple M5 with 10 cores running macOS.

## Search

| Command | Median | 95th percentile | Fastest | Peak memory |
|---|---:|---:|---:|---:|
| `bbrain query` | 6.1 ms | 10.6 ms | 3.9 ms | 10.8 MiB |
| `bbrain dupes` | 4.3 ms | 7.4 ms | 3.0 ms | 6.6 MiB |
| `rg` | 40.5 ms | 56.9 ms | 29.9 ms | 9.4 MiB |
| `git log` | 48.9 ms | 123.6 ms | 15.7 ms | 36.3 MiB |

- **Corpus:** a private repository with 2,478 Python, Blood, TypeScript and JavaScript files and its last 500 commits. It had no todos, specs or decisions in this run. The index held 67,144 items and 891,312 postings.
- **Rounds:** 10 questions, 25 rounds each, in a new random order every round. Each question ran once before the clock started, so files were already in the page cache.
- **Clock:** the whole process, from start to exit, with output thrown away. Peak memory is the median over the 10 questions.
- **`rg`:** `rg -n -i --hidden` for any word of the question, limited to the same 2,478 files.
- **`git log`:** `git log -500 --oneline -i -F` with one `--grep` per word. A single regular expression was slower, so it was not used.

## Index

| Step | Time | Peak memory |
|---|---:|---:|
| First build | 6.6 s | 113 MiB |
| Refresh, nothing changed | 0.26 s | 9.8 MiB |

The index file took 107 MB.

## Limitations

- The machine was busy with other work (load 15 to 30 on 10 cores), which slows every row. The order was shuffled so that no command got the quiet moments. Expect lower times on an idle machine.
- The time that bbrain prints in its answer is only the lookup, without process start. In this run its median was 2.0 ms. The figures in [STATUS.md](../STATUS.md) come from an earlier run on a larger corpus.
- The three commands do not do the same work. `rg` prints every matching line and `git log` every matching commit. bbrain ranks its hits and says which part of the question it did not find, but it cannot find text inside a function body.
- Index steps were timed once each.
