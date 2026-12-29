# CLAUDE.md — `bbrain`

1. **Rule #1 (`blood guide` first):** Run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi`, and `blood guide list` BEFORE writing Blood code. Never guess Rust or Zig syntax.
2. **Read repo conventions:** Follow [AGENTS.md](AGENTS.md) and `../bloodtools/skills/blood-engineering/SKILL.md`.
3. **Dogfood local `bloodtools` on `PATH`:** Actively use `bbrain` (expands `~/` via `$HOME` and auto-creates parent dirs), `bcomp run -- ...` (compresses by default even in non-TTY shells; `--raw`/`--verbatim` for raw), `bsynth scan --repo . --json`, `bdiff-live`, and `bloodtools doctor` during development.
4. **Blood `0.0.26` laws:** Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files); keep `provide { std.sys.Host }` in `main.blood` and tests only.
5. **Shipping gate:** Pass `blood check && blood lint && blood test` (`0` lint findings) and `./bbrain torture-check --all --json` (`20/20`). Zero PII/private paths; never touch `logo/` or `LICENSE`.

Keep per-repo source watermarks separate from Git history. Check `--full`, both workspace formats, deletion and `warnings` on GAP and ALREADY_BUILT in torture #17. Torture #18 covers features whose commit also touched surviving files (`REMOVED`, `PARTIAL_REMOVED`), #19 the relevance bar and cap of `warnings`.

Torture #20 covers the command line that agents use without flags: default repository and `~/.cache/bbrain/REPO-HASH.db`, the age of the index in every answer (`index_age_s`), the exact build command when the index is missing, and errors that name the flag. `cli.blood` holds one flag table per command; it drives `--help` and the argument check, so add a new flag there first. Version `1.5.0`.
