# AGENTS.md — `bbrain`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.26` engineering laws and shipping gate.

## Blood `0.0.26` Hard Laws
- Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files; prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings) after edits (auto-syncs disk).

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index` then `bbrain query "<symbol or concept>"` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- `bcomp run -- blood test` to compress verbose test/build output before reading it (compresses by default even in non-TTY agent shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported)
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live claim-check --files <paths> --repo . --json` when checking parallel worktrees
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bbrain`)
- Run `./bbrain torture-check --all --json` (`20/20` torture checks) after indexing, WAL, semantic, or MCP edits.
- Preserve offline `< 5 ms` query latency, `Done != Live` status tracking (reverts/re-lands/flags), leading `~/` expansion via `$HOME` + automatic parent-dir creation, DB/usage exit code `2`, `bbrain mcp --db PATH`, `BBRAIN_OFF=1` (MCP only), and zero lock errors under concurrent WAL readers.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets.

Keep per-repo source watermarks separate from Git history. Check `--full`, both workspace formats, deletion and `warnings` on GAP and ALREADY_BUILT in torture #17. Torture #18 covers features whose commit also touched surviving files (`REMOVED`, `PARTIAL_REMOVED`), #19 the relevance bar and cap of `warnings`.

Torture #20 covers the command line that agents use without flags: default repository and `~/.cache/bbrain/REPO-HASH.db`, the age of the index in every answer (`index_age_s`), the exact build command when the index is missing, and errors that name the flag. `cli.blood` holds one flag table per command; it drives `--help` and the argument check, so add a new flag there first. Version `1.5.0`.
