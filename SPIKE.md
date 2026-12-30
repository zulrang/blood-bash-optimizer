# Technical Evaluation & Spike Report: `blood-bash-optimizer`

**Date:** 2026-12-30  
**Environments:** Linux `x86_64`, macOS `arm64`, Windows `x86_64` — Blood `0.0.26`, Claude Code `v2.1.352`, SQLite `3.54.x`  
**Decision:** **GO for Linux x86-64, macOS arm64, and Windows x86-64** (released as `v0.1.0` via 3-platform GitHub Actions).

---

## Executive Summary

We set out to evaluate whether a single-binary Claude Code `PostToolUse` Bash compressor written in **Blood** using Blood's pure-Blood SQLite 3 library (`bsqlite`) and `std.compress.zstd` can compress verbose command output with low latency, fail-open safety, and zero background daemons.

**Every technical gate passed across all three platforms (Blood `0.0.26`):**

1. **Claude Code `v2.1.352` (and `@anthropic-ai/claude-agent-sdk` hosts) honors `hookSpecificOutput.updatedToolOutput` for built-in `Bash`.** Verified statically in `/usr/lib/claude-code/claude` and **verified live** in isolated headless Claude Code runs: the hook completed in **7 ms** on Blood `0.0.26` (11 ms on the initial `0.0.21` prototype), wrote the `zstd`-compressed archive (`75%–95%` storage savings), produced zero schema-validation warnings, and Claude verbatim quoted the rewritten output and `expand` footer.
2. **Native Blood startup eliminates daemon plumbing across all 3 OSes.** Release binaries (`5.7–6.4 MB`) start cold in **1.15 ms** (Linux), **2.43 ms** (macOS arm64), and **4.44 ms** (Windows x86-64), execute pass-through hooks in **1.2–4.8 ms**, and compress + redact + archive typical 7–20 KB outputs in **3–25 ms**.
3. **`bsqlite` WAL survives 12-way concurrent multi-process hook bursts on Linux, macOS, and Windows** once an app-level `Busy` retry loop wraps `open_rw` + writes: **12/12 parallel `hook` invocations** against a brand-new database with throttled auto-prune enabled completed with **0 errors** and `PRAGMA integrity_check = ok` on all three OSes (`17.3 ms` wall on Linux, `139.5 ms` on macOS, `778.3 ms` on Windows NTFS).
4. **Full bidirectional interop with system `sqlite3` (`3.54.x`), Python `sqlite3`, and `/usr/bin/zstd`** passed `PRAGMA integrity_check = ok` and exact byte-for-byte roundtrips.
5. **Adversarial fail-open testing (`20/20` hostile cases)** caught and fixed a real `SIGPIPE` crash on closed stdout pipes; all 20 cases exit `0` with `0 B` stderr and zero Blood runtime traps.
6. **Upgrading from Blood `0.0.21` to `0.0.26` required zero source API changes** and unlocked full Windows x86-64 build, test (`54/54`), and release-workflow parity.

---

## 1. Claude Code Hook Contract

### Static binary findings (`/usr/lib/claude-code/claude`, `v2.1.352`)
- `updatedToolOutput` is supported for **all tools**, superseding `updatedMCPToolOutput`.
- Claude Code validates `updatedToolOutput` against the tool's expected output shape; on mismatch it falls back to the original output and logs `tengu_fizzy_spring`.
- **Key rule:** Preserve all fields of the incoming `tool_response` JSON object verbatim (`stderr`, `interrupted`, `isImage`, `noOutputExpected`, `returnCodeInterpretation`, etc.) and replace **only** `stdout`. Do **not** fabricate extra fields such as `exit_code`.
- **Agent SDK hosts:** Hosts embedding `@anthropic-ai/claude-agent-sdk` invoke the system `claude` binary from `PATH` (`v2.1.352`) and load `~/.claude/settings.json` (or the profile's own `settings.json` when configured with a separate home path).
- **Harness boundary:** Harnesses without a `PostToolUse` `updatedToolOutput` API are out of scope; this tool targets Claude Code CLI and Claude Agent SDK sessions.

### Isolated live Claude Code verifications
Verified in isolated headless `claude -p --model haiku --no-session-persistence --setting-sources "" --settings <tmp> --tools Bash --permission-mode bypassPermissions --debug=hooks` runs across three stages:

- **Initial spike (`0.0.21`, `grep -n` over 60-line corpus, `6,854 B`):** Hook finished in **11 ms**, compressed `6,854 B -> 1,565 B`, archived `370 B` zstd (`94%` savings), `0` schema warnings.
- **Hardened chained pipe (`0.0.21`, `cd ... && grep -n ... | sort`, `9,463 B`):** Compressed `9,463 B -> 1,250 B`, archived `424 B` zstd (`95%` savings), `0` `tengu_fizzy_spring` / schema warnings, exact `expand` roundtrip.
- **Blood `0.0.26` release binary (`ls -la /etc`, `10,057 B`):**
  ```text
  PostToolUse:Bash [.../blood-bash-optimizer hook] finished with status 0 (7ms)
  [Full output archived (10057 -> 3760 bytes, ls) — read without re-running via: .../blood-bash-optimizer expand bc19c593811fd9d0]
  ```
  - **Schema rejection check:** Zero occurrences of `tengu_fizzy_spring`, `does not match`, `error`, or `warn` in `debug.log`.
  - **Archive DB:** `1` entry (`10,057 B -> 2,417 B` zstd, `75%` savings, `last_prune_at` populated).
  - **Model observation:** Claude quoted the exact `[Full output archived ... expand <id>]` footer verbatim.

---

## 2. `bsqlite` Concurrency, Interop, Permissions & FTS5

### Multi-process WAL stress test (12 parallel processes × 10 × 8 KB writes = 120 rows, Linux)

| Mode | Wall (ms) | Rows OK / Busy | Per-write med / p95 (ms) | `sqlite3` integrity |
|---|---:|---:|---:|---|
| Cold DB, no app retry | 78.2 | 114 / 6 (failed 5/5 trials: 112–117/120) | 1.0 / 24 | `ok`, `wal` |
| Pre-init DB, no app retry | 74.6 | 120 / 0 | 1.0 / 24 | `ok`, `wal` |
| Cold DB + **app retry** | 75.4 | **120 / 0 (4/4 trials = 480/480)** | 1.0 / 26 | `ok`, `wal` |
| Pre-init + `transaction_immediate` + retry | 79.0 | 120 / 0 | 1.0 / 26 | `ok`, `wal` |

### Cross-platform 12-way `hook` burst (Blood `0.0.26`, fresh DB, `BBO_PRUNE_INTERVAL_SECS=21600`)

12 barrier-synchronized `hook` processes writing distinct compressible payloads against a brand-new database:

| Platform | Exit `0` / Valid JSON | Burst Wall (ms) | Worker Min / Med / Max (ms) | SQLite Integrity & Mode | Zstd Savings |
|---|---|---:|---:|---|---:|
| Linux `x86_64` | **12/12** / **12/12** | **17.29** | `5.11 / 6.16 / 13.28` | `ok`, `wal`, `12` (`/usr/bin/sqlite3` `3.54.1`) | 93% |
| macOS `arm64` | **12/12** / **12/12** | **139.50** | `50.1 / 71.4 / 138.1` | `ok`, `wal`, `12` (`/usr/bin/sqlite3` `3.54.0`) | 94% |
| Windows `x86_64` | **12/12** / **12/12** | **778.32** | `32.21 / 254.30 / 777.46` | `ok`, `wal`, `12` (Python `sqlite3`) | 94% |

All three platforms populated `meta.last_prune_at` and reported `0` stderr bytes across all 12 workers.

### Critical `bsqlite` & cross-platform discoveries
1. **Cold-start `Error.Busy` requires app-level retry:** `bsqlite.Database.open_rw` takes no busy-timeout parameter, so `set_busy_timeout` can only be set *after* `open_rw` returns. Wrapping `open_rw` + WAL setup + write in a bounded retry loop with backoff eliminated all cold-start lock failures (`0/480` in stress trials, `36/36` across 3-OS bursts).
2. **Sidecar file permissions are hardcoded `0o644` on POSIX:** Even when `archive.db` is `0o600`, `bsqlite` creates `-wal`, `-shm`, and `-journal` with mode `0o644`. **Keeping the database inside a `0o700` directory is mandatory on POSIX** so other local users cannot read sidecars.
3. **Windows directory handles & path separators:** `parent_dir` handles both `/` and `\` (preserving drive roots like `C:\`), `ensure_private_dir`/`ensure_private_file` treat POSIX `set_file_mode` / directory `open` errors as best-effort after `make_dir_all` succeeds, and `default_db_path()` falls back to `%LOCALAPPDATA%\blood-bash-optimizer\archive.db` and `%USERPROFILE%\.local\state\blood-bash-optimizer\archive.db` when `XDG_STATE_HOME`/`HOME` are unset.
4. **External tool interop:** Rows written by `bsqlite` + `std.compress.zstd` read cleanly in `/usr/bin/sqlite3` and Python `sqlite3`, and blobs compressed by `/usr/bin/zstd` expand byte-for-byte identically in Blood.
5. **FTS5 status:** `CREATE VIRTUAL TABLE docs USING fts5(command, body)` + `MATCH` works directly via SQL in `bsqlite`, though column qualifiers like `UNINDEXED` are rejected.

---

## 3. Cross-Platform Latency, Memory & Compression Benchmarks

### Blood `0.0.26` 3-platform comparison (10 runs per case, median wall ms)

| Case | Linux `x86_64` (`6.4 MB`) | macOS `arm64` (`5.7 MB`) | Windows `x86_64` (`6.38 MiB`) | Verification |
|---|---:|---:|---:|---|
| `version` (cold startup) | **1.15 ms** | **2.43 ms** | **4.44 ms** | Exact version, `0` stderr |
| `passthrough-short` (`50 B`) | **1.17 ms** | **2.25 ms** | **4.77 ms** | Empty stdout, no DB created |
| `kubectl get pods -A` (80 rows) | **2.98 ms** | **21.86 ms** | **15.25 ms** | Row 65 `CrashLoopBackOff` verbatim |
| `RUST_LOG=info cargo build 2>&1` | **3.06 ms** | **25.07 ms** | **15.76 ms** | `error[E0308]` block verbatim |
| `git grep -n needle \| sort \| uniq` (`20 KB`) | **3.38 ms** | **25.68 ms** | **15.63 ms** | Neutral pipe resolved to `grep` |
| `large-500kb` (4 secret formats) | **15.68 ms** | **29.49 ms** | **20.63 ms** | `0/4` leaked in `expand`, `<= 2,200 B` |

### Extended Linux `x86_64` handler, large-payload & peak RSS measurements

Measured via a C `wait4` (`ru_maxrss`) + `CLOCK_MONOTONIC` harness over 10 runs per case:

| Case | Handler | Raw → Out (B) | Reduction | Median (ms) | Peak RSS (KB) |
|---|---|---:|---:|---:|---:|
| `passthrough-pipe-limiter` (`git grep \| head -n 20`) | `—` | 15,419 → passthrough | 0.0% | **1.88** | 4,680 |
| `git-status-8kb` (`cd /tmp && git status 2>&1`) | `git-status` | 8,217 → 1,355 | 83.5% | **6.28** | 9,992 |
| `lint-ruff-15kb` (`ruff check .`, 120 findings) | `lint` | 13,428 → 4,382 | 67.4% | **6.54** | 9,920 |
| `tree-15kb` (200 lines + `node_modules`) | `tree` | 16,145 → 8,233 | 49.0% | **5.30** | 9,904 |
| `test-blood-15kb` (150 pass + 1 fail) | `test` | 15,547 → 418 | 97.3% | **16.18** | 10,012 |
| `large-3mb` | `grep` | 3,145,629 → 513 | 99.98% | **69.99** | 27,968 |
| `expand-3mb` | `expand` | 3,145,629 → 3,145,629 | — | **9.70** | 12,560 |

- All large payloads (`500 KB`, `3 MB`) stayed cleanly beneath Claude Code's `~2,206 B` persisted preview stub size.
- Secret redaction verified across both `command` and `stdout` (`AKIA...`, `ghp_...`, JSON `"api_key"`, YAML `password:`, `Authorization: Basic`, Bearer JWT, URL passwords, PEM private keys) before hitting disk.
- **Release build times (Blood `0.0.26`):** `7.09 s` on macOS `arm64`, `12.82 s` on Windows `x86_64`.

---

## 4. Adversarial Fail-Open Gauntlet & Bug Fixed

All **20/20** hostile cases verified with exit code `0`, `0 B` stderr, and zero Blood runtime traps:

- Empty stdin, whitespace, truncated JSON, invalid JSON, 256-level deeply nested objects & arrays: **PASS**.
- Raw invalid UTF-8 bytes in stdin and JSON wrapper: **PASS**.
- Escaped `\u0000` and raw `0x00` NUL bytes in stdout: **PASS**.
- Oversized `6 MiB` stdin (above 5 MiB cap): **PASS**.
- Unwritable DB path (`/dev/null/bad/archive.db`): **PASS** (fails open without error).
- Malformed env vars (`BBO_PRUNE_INTERVAL_SECS=abc`, `BBO_MAX_AGE_SECS=-999999999999999999999`, `BBO_MAX_ROWS=not_a_number`): **PASS** (falls back to default policy).
- Hostile command strings (200× nested unmatched quotes/backslashes, 64 KB single-line command): **PASS**.
- Unclosed `-----BEGIN PRIVATE KEY-----` followed by a blank line and trailing log lines: **PASS** (redacts key block without swallowing trailing text).
- Multi-byte UTF-8 (`中🔥é`) crossing the `1,900 B` trim boundary on `grep`, `build`, `lint`, `tree`, and `list` outputs (`> 30 KB` raw): **PASS** (`0` UTF-8 boundary traps).
- **Closed stdout pipe (`SIGPIPE` / broken pipe) — BUG CAUGHT & FIXED:**
  - *Initial failure (Linux):* Terminated with signal `-13` (`SIGPIPE`). `std.sys.Stdio.write_out_or_broken_pipe` only returns `false` for `EPIPE` when `SIGPIPE` is ignored; Blood defaults `SIGPIPE` to `SIG_DFL`.
  - *Fix:* Added `std.sys.Process` to `main()` and called `std.sys.Process.ignore_sigpipe()` at startup ([main.blood](main.blood)). Re-verified exit `0`, `0 B` stderr on Linux, macOS, and Windows.

---

## 5. Blood `0.0.26` Ergonomics & Cross-Platform Notes

### What worked great
- `std.json.Doc` + `std.json.Writer` (`field_raw` + `f.value.encode()`) made unknown-field-preserving JSON rewrites clean and zero-copy on reads.
- `regex.Teddy` SIMD multi-literal prefiltering kept secret redaction fast across both `command` and `stdout` with a single reusable `Redactor`.
- `std.sys.Stdio.Capture` made in-process hook tests fast (**54/54** passing, **0** lint findings across all 9 `.blood` files on all 3 platforms).
- Upgrading from `0.0.21` to `0.0.26` required zero source API rewrites (`blood pkg update` updated `bsqlite` and `regex` cleanly).
- Pure-Blood `bsqlite` + `std.compress.zstd` produced self-contained native executables with no `libsqlite3` or runtime library dependencies.

### Constraints & operational notes
- **Pre-alpha toolchain (`0.0.26`):** Blood `0.0.26` enforces a minimum checkout pin and matching lockfile ref pins (`refs/tags/v0.0.26`); fresh clones must run `blood pkg fetch` once before `blood check`/`test`/`build`.
- **Release-mode traps:** Overflow, out-of-bounds indexing, and mid-codepoint string slicing trap even in `--release` (and skip `defer`). All handlers strictly use `get_view`, `floor_char_boundary`, checked/saturating math, explicit loop counter types (`loop (i: u64 = 0)`), and `std.SecureMap`.
- **Compiler/CI toolchain notes:**
  - Linux: Clang 18+ (`clang` + `lld` on `ubuntu-latest`); avoid Clang 23.1.5/23.1.6 due to LLVM's loop-vectorization warning.
  - macOS `arm64`: Built-in Xcode Command Line Tools on `macos-15` work with no extra LLVM install.
  - Windows `x86_64`: GitHub Actions pins LLVM `21.1.8` (`clang.exe`, `lld-link.exe`, `LLVM-C.dll`) with `BLOOD_LLVM_DLL`, `BLOOD_LIBLLVM`, and `BLOOD_WIN_DIRECT_LLD=1`.

---

## 6. Hardening Completed & Remaining Follow-Ups

### Completed since initial spike
- [x] Throttled automatic archive pruning (`meta.last_prune_at`, env-configurable `BBO_PRUNE_INTERVAL_SECS` / `BBO_MAX_AGE_SECS` / `BBO_MAX_ROWS`, retry-safe `prune_old`, `db_bytes` + `last_prune_at` in `stats`).
- [x] Shell chain/pipe/redirect/wrapper command parser + 4 additional handlers (`build`, `lint`, `tree`, `list`) + `git grep` + `blood test`/`bun test` support (11 handlers total).
- [x] Expanded single-pass `Redactor` covering JSON/YAML/Basic auth/Slack/URL/PEM edge cases, redacting both `command` and `stdout`, plus pre-archive key & budget checks preventing orphan DB rows.
- [x] Upgraded to Blood `0.0.26`, added Windows path/permission portability, and verified natively on Linux `x86_64`, macOS `arm64`, and Windows `x86_64`.
- [x] Added SHA-256-verified 3-platform GitHub Actions CI (`.github/workflows/ci.yml`) and Release (`.github/workflows/release.yml`) workflows and published `v0.1.0`.

### Remaining optional follow-ups
1. Run controlled transcript evaluations to measure end-to-end token savings and task accuracy before enabling the hook globally.
2. Wire `blood-bash-optimizer hook` into `~/.claude/settings.json` (and any isolated profile `settings.json` files) once evaluated.
