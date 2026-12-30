# blood-bash-optimizer

A native-compiled Claude Code `PostToolUse` hook for `Bash` written in **Blood `0.0.26`**, using Blood's pure-Blood SQLite 3 library (`bsqlite`) and `std.compress.zstd` for local output archiving.

Zero daemons, zero C FFI dependencies, and ~3–6 ms typical runtime.

> **Status:** Hardened on Blood `0.0.26` with cross-platform support for Linux x86-64, macOS arm64, and Windows x86-64 (54 unit tests, 0 lint findings). See [SPIKE.md](SPIKE.md) for the initial evaluation report.

## What it does

1. **`hook`** — Invoked directly by Claude Code `PostToolUse` (`matcher: "Bash"`).
   - Reads the hook JSON payload from stdin (capped at 5 MiB) and **always fails open** (exit `0`, empty stdout) on any error, skip gate, or archive failure — never writing orphan DB rows on pass-through.
   - Parses chained (`&&`, `||`, `;`), piped (`|`), redirected (`2>&1`), and wrapped (`env`, `timeout`, `sudo`, `nice`, `time`, `KEY=VAL`) commands so explicit limiters (`| head`, `| tail`, `| jq`, `| wc`) pass through untouched while neutral pipes (`| sort | uniq`) resolve to the producing command.
   - Compresses verbose stdout across 11 handlers:
     - `git status`, `git log`
     - `grep` / `rg` / `ag` / `ack` / `git grep`
     - `find`, `ls`, `tree`
     - Test runners (`blood test`, `cargo test`, `pytest`, `uv run pytest`, `go test`, `bun test`, `jest`, `vitest`, `npm`/`pnpm`/`yarn`/`make test`)
     - Build tools (`cargo build`/`check`, `blood build`/`check`, `tsc`, `make`, `cmake`, `vite`, `webpack`, `esbuild`, `bun`/`npm`/`pnpm`/`yarn build`, `go build`, `uv sync`, `pip install`) — collapsing progress chatter while preserving errors and warnings verbatim
     - Linters (`ruff`, `eslint`, `flake8`, `mypy`, `pyright`, `biome`, `oxlint`, `golangci-lint`, `shellcheck`, `blood lint`, `cargo clippy`)
     - Tabular/package lists (`kubectl get`, `docker ps`/`images`, `pip`/`uv pip list`, `npm`/`pnpm ls`, `cargo tree`, `gh pr`/`issue`/`run list`) — always keeping unhealthy/error rows (e.g., `CrashLoopBackOff`, `Exited`, `Error`) verbatim
     - Generic consecutive-line repeat folding (`repeat-fold`)
   - Redacts secrets in **both** `command` and raw `stdout` (PEM keys, URL credentials, Bearer/Basic auth, API/cloud/VCS/Slack tokens, `key=value`, JSON/YAML `key: value`) before archiving into a `zstd`-compressed `bsqlite` WAL database inside a `0o700` directory.
   - Runs throttled automatic archive pruning on write (default: once every 6 hours, keeping rows up to 7 days / 2,000 entries).
   - Emits `hookSpecificOutput.updatedToolOutput`, preserving all original `tool_response` fields verbatim and replacing only `stdout` with the compressed view plus an `expand` footer.
2. **`expand <id> [--lines A:B] [--chars N] [--match PATTERN] [--list] [--limit N] [--db PATH]`** — Retrieves archived output from SQLite without re-running the original command.
3. **`prune [--max-age-secs N] [--max-rows N] [--db PATH]`** — Manual archive pruning (retry-safe with `transaction_immediate`).
4. **`stats [--db PATH]`** — Reports archived entry count, byte savings, `db_bytes`, and `last_prune_at`.
5. **`version` / `help` / `--help`** — Version and CLI usage.

## Releases

Prebuilt binaries for Linux (`x86_64`), macOS (`arm64`), and Windows (`x86_64`), along with `SHA256SUMS.txt`, are built in GitHub Actions and published on [GitHub Releases](https://github.com/zulrang/blood-bash-optimizer/releases) for every `v*` tag.

## Build & test

Requires Blood `0.0.26`:

```bash
blood pkg fetch
blood check
blood lint archive.blood archive_tests.blood redact.blood redact_tests.blood compress.blood compress_tests.blood hook.blood hook_tests.blood main.blood
blood test
blood build --release -o _local/blood-bash-optimizer
```

## Example Claude Code hook wiring

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/path/to/blood-bash-optimizer hook"
          }
        ]
      }
    ]
  }
}
```

### Environment variables

- `BBO_DB_PATH` — Override archive DB path (`$XDG_STATE_HOME/blood-bash-optimizer/archive.db`, `$HOME/.local/state/blood-bash-optimizer/archive.db`, or `%LOCALAPPDATA%\blood-bash-optimizer\archive.db` on Windows).
- `BBO_SELF_CMD` — Command path printed in the `[Full output archived ...]` footer (defaults to `blood-bash-optimizer`).
- `BBO_PRUNE_INTERVAL_SECS` — Auto-prune throttle interval in seconds (default `21600` = 6h; set `0` to disable auto-prune).
- `BBO_MAX_AGE_SECS` — Auto-prune retention age in seconds (default `604800` = 7d).
- `BBO_MAX_ROWS` — Auto-prune maximum archived rows to keep (default `2000`).

## Layout

- `package.blood` / `package.lock` — Manifest pinned to Blood `0.0.26` (`bsqlite`, `regex`).
- `archive.blood` / `archive_tests.blood` — WAL `bsqlite` + `zstd` archive with cold-start `Busy` retry, throttled auto-prune, and stats.
- `redact.blood` / `redact_tests.blood` — Reusable `regex.Teddy` prefilter + single-pass credential redactor.
- `compress.blood` / `compress_tests.blood` — Shell chain/pipe/redirect command parser, safety gates, and 11 output handlers.
- `hook.blood` / `hook_tests.blood` — `PostToolUse` streaming JSON rewrite, pre-archive budget verification, and `Stdio.Capture` tests.
- `main.blood` — Unified CLI (`hook`, `expand`, `prune`, `stats`, `version`, `help`).
- `SPIKE.md` — Initial empirical spike report and benchmark baseline.
