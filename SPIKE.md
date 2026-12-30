# Spike Report: `blood-bash-optimizer`

**Date:** 2026-12-30  
**Environment:** Linux `x86_64`, `clang 23.1.5`, Blood `0.0.21`, Claude Code `v2.1.352`, SQLite CLI `3.54.1`  
**Decision:** **GO for Linux x86-64 and macOS arm64** — defer Windows until Blood's Windows toolchain exits experimental status.

---

## Executive Summary

We set out to evaluate whether a single-binary Claude Code `PostToolUse` Bash compressor written in **Blood `0.0.21`** using Blood's pure-Blood SQLite library (`bsqlite`) can compress verbose command output with low latency and zero background daemons.

**The spike succeeded across every technical gate:**

1. **Claude Code `v2.1.352` (and `@anthropic-ai/claude-agent-sdk` hosts) honors `hookSpecificOutput.updatedToolOutput` for built-in `Bash`.** Verified statically in `/usr/lib/claude-code/claude` and **verified live** in an isolated headless Claude Code run: our hook ran in **11 ms total**, wrote the `zstd`-compressed archive (`6,854 B -> 370 B`), produced zero schema-validation warnings, and Claude verbatim quoted the rewritten output and `expand` footer.
2. **Native Blood startup keeps hook execution fast without a background daemon.** The 7.0 MB release binary starts in **1.10 ms median**, executes pass-through hooks in **2.42 ms**, compresses + archives typical 6–21 KB command outputs in **3.1–3.8 ms**, and handles a 3 MB payload in **42.9 ms** (`30.5 MB` max RSS).
3. **`bsqlite` WAL survives concurrent multi-process hook bursts** once an app-level `Busy` retry loop wraps `open_rw` + writes: **12/12 parallel `hook` invocations** against a brand-new database completed in **27.7 ms total wall time** with `PRAGMA integrity_check = ok`, and **4/4 stress trials (480/480 rows)** completed with zero errors.
4. **Full bidirectional interop with system `/usr/bin/sqlite3` and `/usr/bin/zstd`** passed `PRAGMA integrity_check = ok` and exact byte-for-byte roundtrips.
5. **Adversarial testing caught and fixed a real `SIGPIPE` crash**, leaving all 16 hostile/fail-open cases passing with exit code `0` and zero Blood runtime traps.

---

## 1. Claude Code Hook Contract

### Static binary findings (`/usr/lib/claude-code/claude`, `v2.1.352`)
- `updatedToolOutput` is supported for **all tools**, superseding `updatedMCPToolOutput`.
- Claude Code validates `updatedToolOutput` against the tool's expected output shape; on mismatch it falls back to the original output and logs `tengu_fizzy_spring`.
- **Key rule:** Preserve all fields of the incoming `tool_response` JSON object verbatim (`stderr`, `interrupted`, `isImage`, `noOutputExpected`, `returnCodeInterpretation`, etc.) and replace **only** `stdout`. Do **not** fabricate extra fields such as `exit_code`.
- **Agent SDK hosts:** Hosts embedding `@anthropic-ai/claude-agent-sdk` invoke the system `claude` binary from `PATH` (`v2.1.352`) and load `~/.claude/settings.json` (or the profile's own `settings.json` when configured with a separate home path).
- **Harness boundary:** Harnesses without a `PostToolUse` `updatedToolOutput` API are out of scope; this tool targets Claude Code CLI and Claude Agent SDK sessions.

### Isolated live Claude Code verification
Ran an isolated headless `claude -p --model haiku --no-session-persistence --setting-sources "" --settings <tmp> --tools Bash --permission-mode bypassPermissions --debug=hooks` call running `grep -n SPIKE_MATCH_ROW` over a 60-line synthetic corpus (6,854 B):

- **Hook execution (`debug.log`):**
  ```text
  Hooks: Checking first line for async: {"hookSpecificOutput":{"hookEventName":"PostToolUse","updatedToolOutput":{"stdout":"[60 hits across 5 files]\n... [Full output archived (6854 -> 1565 bytes, grep) — read without re-running via: ... expand 92b8405f7e7c2906]","stderr":"","interrupted":false,"isImage":false,"noOutputExpected":false}}}
  Hooks: PostToolUse:Bash [...] finished with status 0 (11ms)
  ```
- **Schema rejection check:** Zero occurrences of `tengu_fizzy_spring`, `does not match`, `error`, or `warn` in `debug.log`.
- **Archive DB:** `1` entry (`6,854 B -> 370 B` zstd, `94%` storage savings).
- **Model observation:** Claude quoted the exact `[Full output archived (6854 -> 1565 bytes, grep) ... expand 92b8405f7e7c2906]` footer verbatim.

---

## 2. `bsqlite` Concurrency, Interop, Permissions & FTS5

### Multi-process WAL stress test (12 parallel processes × 10 × 8 KB writes = 120 rows)

| Mode | Wall (ms) | Rows OK / Busy | Per-write med / p95 (ms) | `sqlite3` integrity |
|---|---:|---:|---:|---|
| Cold DB, no app retry | 78.2 | 114 / 6 (failed 5/5 trials: 112–117/120) | 1.0 / 24 | `ok`, `wal` |
| Pre-init DB, no app retry | 74.6 | 120 / 0 | 1.0 / 24 | `ok`, `wal` |
| Cold DB + **app retry** | 75.4 | **120 / 0 (4/4 trials = 480/480)** | 1.0 / 26 | `ok`, `wal` |
| Pre-init + `transaction_immediate` + retry | 79.0 | 120 / 0 | 1.0 / 26 | `ok`, `wal` |

**End-to-end 12-way `hook` burst** (12 simultaneous `hook` processes against a brand-new DB behind a barrier):
- **12/12** exited `0`, emitted valid `updatedToolOutput` JSON (`2,953 B` each), and wrote all 12 rows.
- Per-worker latency: `8.29–16.16 ms`; total burst wall time: **`27.70 ms`**; `PRAGMA integrity_check = ok`.

### Critical `bsqlite` discoveries
1. **Cold-start `Error.Busy` requires app-level retry:** `bsqlite.Database.open_rw` takes no busy-timeout parameter, so `set_busy_timeout` can only be set *after* `open_rw` returns. Wrapping `open_rw` + WAL setup + write in a bounded retry loop with backoff eliminated all cold-start lock failures (0/480).
2. **Sidecar file permissions are hardcoded `0o644`:** Even when `archive.db` is `0o600`, `bsqlite` creates `-wal`, `-shm`, and `-journal` with hardcoded mode `420` (`0o644`). **Keeping the database inside a `0o700` directory is mandatory** so other local users cannot read sidecars.
3. **`sqlite3` CLI (`3.54.1`) & `/usr/bin/zstd` interop:** Rows written by `bsqlite` + `std.compress.zstd` read cleanly in `/usr/bin/sqlite3`, and rows inserted via `/usr/bin/sqlite3` (including blobs compressed by `/usr/bin/zstd`) expand byte-for-byte identically in Blood.
4. **FTS5 status:** `CREATE VIRTUAL TABLE docs USING fts5(command, body)` + `MATCH` works directly via SQL in `bsqlite`, but column qualifiers like `UNINDEXED` are rejected (`unsupported SQLite feature`).

---

## 3. Latency, Memory & Compression Benchmarks

Measured on the compiled release binary (`7.0 MB`, stripped, `blood 0.0.21`) over 10 runs per case; true child peak RSS measured via a minimal C `fork`/`execv`/`wait4` harness:

| Case | Raw (B) | Output (B) | Reduction | Median (ms) | p95 (ms) | Max (ms) | Max RSS (KB) | Zstd Row (B) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `version` (cold startup) | — | — | — | **1.10** | 1.15 | 1.19 | — | — |
| `passthrough-short` (`50 B`) | 50 | 50 | 0.0% | **2.42** | 2.91 | 3.22 | 4,388 | 0 |
| `passthrough-nonbash` (`Read 10 KB`) | 10,240 | 10,240 | 0.0% | **2.42** | 2.71 | 2.71 | 4,316 | 0 |
| `git-status-6kb` | 7,619 | 2,069 | 72.8% | **3.12** | 3.49 | 3.56 | 9,676 | 687 |
| `grep-15kb` | 21,036 | 6,902 | 67.2% | **3.55** | 4.18 | 4.19 | 9,780 | 907 |
| `ls-12kb` | 12,281 | 7,606 | 38.1% | **3.76** | 3.98 | 3.99 | 9,684 | 597 |
| `test-15kb` | 13,417 | 865 | 93.6% | **3.66** | 3.91 | 3.93 | 9,720 | 950 |
| `large-500kb` (with secrets) | 512,000 | 2,029 | 99.6% | **12.73** | 14.27 | 14.34 | 14,116 | 10,866 |
| `large-3mb` | 3,145,728 | 516 | 100.0% | **42.87** | 46.88 | 48.66 | 30,528 | 28,680 |
| `expand-15kb` | 21,036 | 21,036 | — | **3.39** | 3.87 | 3.94 | 9,088 | — |
| `expand-3mb` | 3,145,728 | 3,145,728 | — | **7.16** | 8.22 | 8.25 | 12,144 | — |
| `expand-3mb-match` | 786 | 786 | — | **6.25** | 7.77 | 8.17 | 12,376 | — |

- `large-500kb` secret redaction verified via `expand`: both `AKIA...` and `sk-...` were redacted before hitting disk.
- Both `large-500kb` (`2,029 B`) and `large-3mb` (`516 B`) stayed cleanly beneath Claude Code's `~2,206 B` persisted preview stub size.
- **Build times:** Cold `--release` build with `bsqlite` + `regex` took `81.7 s` (`--dev`: `25.5 s`), while cached incremental release rebuilds took **`1.58 s`**.

---

## 4. Adversarial Fail-Open Gauntlet & Bug Found

All 16 hostile cases verified against the post-fix binary (zero traps, zero non-zero exits, zero stderr):

- Empty stdin, whitespace, truncated JSON, invalid JSON, 256-level deeply nested JSON: **PASS** (`1.3–1.8 ms`).
- Raw invalid UTF-8 bytes in stdin and JSON wrapper: **PASS** (`1.6 ms`).
- Escaped `\u0000` and raw `0x00` NUL bytes in stdout: **PASS** (`1.1–1.7 ms`).
- Oversized `6 MiB` stdin (above 5 MiB cap): **PASS** (`16.7 ms`).
- Single `1 MB` line + triggered `grep` sweep with multi-byte CJK/emoji UTF-8 characters crossing every offset `1830..1909` near the `1,900 B` trim boundary: **PASS** (0 UTF-8 boundary traps).
- Unwritable DB path (`/dev/null/impossible/archive.db`): **PASS** (fails open in `2.1 ms`).
- **Closed stdout pipe (`SIGPIPE`) — BUG CAUGHT & FIXED:**
  - *Initial failure:* Terminated with signal `-13` (`SIGPIPE`). `std.sys.Stdio.write_out_or_broken_pipe` only returns `false` for `EPIPE` when `SIGPIPE` is ignored; Blood defaults `SIGPIPE` to `SIG_DFL`.
  - *Fix:* Added `std.sys.Process` to `main()` and called `std.sys.Process.ignore_sigpipe()` at startup ([main.blood](main.blood)). Re-verified: exit `0`, `0 B` stderr.

---

## 5. Blood `0.0.21` Ergonomics & Platform Trade-offs

### What worked great
- `std.json.Doc` + `std.json.Writer` (`field_raw` + `f.value.encode()`) made unknown-field-preserving JSON rewrites clean and zero-copy on reads.
- `regex.Teddy` SIMD multi-literal prefiltering kept redaction practically free on clean outputs.
- `std.sys.Stdio.Capture` made in-process hook tests fast (`32/32` passing, `0` lint findings on project files).
- Pure-Blood `bsqlite` + `std.compress.zstd` produced a self-contained single binary with no runtime library dependencies beyond libc/libm/libpthread/libdl.

### Real friction & constraints to keep in mind
- **Pre-alpha toolchain (`0.0.21`):** No backward-compatibility guarantees; upgrades to `0.0.22+` may require syntax/API updates.
- **Release-mode traps:** Overflow, out-of-bounds indexing, and mid-codepoint string slicing trap even in `--release` (and skip `defer`). Every new handler must stick to `get_view`, `floor_char_boundary`, checked/wrapping math, `loop (...)`, and `std.SecureMap`.
- **Minor language quirks hit:** No `+` for `str` (use interpolation/`Bytes`), `view str` needs `.to_owned()` rather than `.clone()`, `mut x: T` param syntax, `$$` to escape literal `$` before identifiers, explicit types on `loop (i: u64 = 0)`, and `blood pkg add bsqlite` requires explicit `--caps Clock,Fs,Stdio`.
- **Platform support:** Verified on Linux x86-64 and supported on macOS 15+ arm64 (pending live runtime smoke check); Windows support in Blood `0.0.21` is still experimental and deferred.

---

## 6. Recommended Next Steps (If Proceeding Beyond Spike)

1. **Add automatic throttled pruning inside `hook`** (e.g., prune rows older than 7 days / >2,000 rows once every N minutes so `archive.db` stays bounded without adding per-call latency).
2. **Add remaining high-value handlers** (`build`/`tsc`/`cargo build`, `lint`/`ruff`/`eslint`, `tree`, `docker ps`/`kubectl get`/`pip list`/`npm ls`) and evaluate comprehension on real session transcripts.
3. **Verify on macOS arm64** (`blood test` + `blood build --release` + 12-way WAL burst) before wiring into `~/.claude/settings.json`.
