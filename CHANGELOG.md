# Changelog

All notable changes to `bspent` are documented in this file.

## [v0.0.2] - 2026-12-25

Upgrades `bspent` to **Blood `0.0.23`**, fixes three pre-existing storage/TLS/rate-limit boundary bugs surfaced during the upgrade audit, migrates all concurrency formal proofs to exhaustive `verify.Model` BFS with exact-identity mutation gates, and expands offline real-TLS 1.3 and SQLite fault-injection qualification.
Config schema v1 / SQLite state schema v1 / IPC protocol schema v2 (unchanged).

### Action Required
None for binary users. Source builds require Blood `0.0.23` (pinned in `workspace.blood` and `package.lock`); Blood `0.0.23` moves default package caches to `~/.cache/blood/v1/pkgs` and workspace stores out of `.blood/`.

### Fixed
- **SQLite error classification (`runtime/store.blood`):** Replaced hijacked `bsqlite.Error` sentinels (`NotFound` in `record_evidence`, and `{NotFound, ResourceLimit, Usage}` in `reserve_lookup_budget` and `authorize_replacement_audited`) with a dedicated typed `StoreRefusal` error inside `transaction_immediate`, ensuring genuine SQLite engine failures (such as WAL `ResourceLimit` or `ENOSPC`) always latch `storage_fault` instead of masquerading as `lookup_limit_reached` or `revision_limit_reached`.
- **TLS read-phase polling (`runtime/wire.blood`, `runtime/os.blood`):** Added `wait_fd_poll_events` and updated `exchange_tls_vectored` read waits to monitor `POLLIN | POLLOUT` whenever `tls.io.Stream.wants_write()` is true (matching `tls.io.Stream.read`'s readiness contract so reciprocal TLS 1.3 `KeyUpdate` backpressure cannot mask incoming response bytes).
- **HTTP-date `Retry-After` rounding (`runtime/wire.blood`):** Rounded positive sub-second `Retry-After` HTTP-date deltas conservatively upward (`ceil`) instead of flooring.

### Upgraded & Hardened
- **Blood `0.0.23` toolchain & locked packages:** Upgraded `workspace.blood`, `package.lock` (8 verified packages including capability-free transitive `pkg/html` via `pkg/http`, zero capability widening), and CI/release workflows (`~/.cache/blood/v1/pkgs`), inheriting `pkg/bsqlite` rollback index coverage preservation (`#4485`), WAL `-shm` opener race hardening (`#4208`), `ORDER BY LIMIT` trimmed index scans (`#4531`), `tls.Session.peer_closed` preservation, `pkg/verify` SplitMix property seed derivation (`#3658`), compiler loop-local ownership liveness (`#1395`), and smaller native binaries (`~4.4 MiB` macOS arm64 vs `~5.2 MiB` on `0.0.22`; `~5.5 MiB` Linux x86_64 vs `~6.8 MiB` on `0.0.22`).
- **Exhaustive `verify.Model` concurrency proofs (`core/write_fence_spec_tests.blood`):** Migrated all 6 concurrency models (replacing removed `verify.explore_dpor`) to exhaustive `verify.Model` BFS (preserving real `AuthorityKernel` transitions on the concurrent-submission race) with **26 exact-identity fail-first mutation gates** (`8` single-work/breaker + `1` linearizability + `8` persistence-phase + `9` concurrency) asserting exact `verify.FailureId` invariants.
- **Expanded boundary & chaos qualification (`runtime/runtime_tests.blood`):** Added offline real-TLS 1.3 qualification (`close_notify` vs raw TCP EOF truncation, partial ciphertext record EOF, real `SafeReadPool` idle eviction and direct `tls.Session.peer_closed()` rejection, differential send-backpressured `POLLIN | POLLOUT` vs `POLLOUT`-only polling gate, and HTTP-date `Retry-After` ceiling), isolated `SimHost` `ENOSPC` storage-fault and post-fault recovery tests for `reserve_lookup_budget` and `authorize_replacement_audited`, strict `work_id ASC` tied-timestamp `idx_works_updated` admin `list` ordering tests, and an extended `SimHost` EIO sweep preserving strict pre-commit assertions while exercising post-commit WAL fault points (56 uncached Blood tests).

### Install
- Source (Blood `0.0.23`): `blood build bspent.cli.main --opt z --lto full -o ./bspent`
- Prebuilt archives attached below: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, and `aarch64-apple-darwin`.

### Verify
- Linux archives and SPDX SBOM: `sha256sum -c SHA256SUMS`
- macOS archive: `shasum -a 256 -c bspent-v0.0.2-aarch64-apple-darwin.tar.gz.sha256`
- Build provenance (run once per artifact):
  - `gh attestation verify bspent-v0.0.2-x86_64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.2-aarch64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.2-aarch64-apple-darwin.tar.gz -R tomismeta/bspent`

[README](https://github.com/tomismeta/bspent/blob/v0.0.2/README.md) · [SECURITY](https://github.com/tomismeta/bspent/blob/v0.0.2/SECURITY.md) · [Changelog](https://github.com/tomismeta/bspent/blob/v0.0.2/CHANGELOG.md)

## [v0.0.1] - 2026-12-24

Initial public release of `bspent` — a local at-most-once HTTP write boundary for agents, implemented in pure native Blood (`0.0.22`) with zero custom C code and zero `std.Unsafe`.
Config schema v1 / SQLite state schema v1 / IPC protocol schema v2.

### Action Required
None.

### For Agents
- **At-most-once writes:** `bspent call` requires an explicit `--work-key` on every mutation, commits intent to `effects.sqlite3` and an external monotonic witness before minting a compile-time `linear struct WriteTicket -> DispatchedLease`, and replays recorded receipts instead of dispatching a second write.
- **Deterministic recovery contract:** Uniform compact JSON on stdout with closed exit codes `0..=4` and a closed `next` action (`done`, `inspect`, `retry_same_request`, `fix_input`, `operator_required`).
- **Safe reads and offline preflight:** Read routes pass through with secret scrubbing and zero SQLite write overhead (with bounded `<= 2` keep-alive pooling on explicit `safe_read = true` routes); `bspent capabilities` exposes live route schemas and `bspent preview <route>` projects requests offline without loading credentials.
- **Fail-closed response encoding:** Outbound requests enforce `Accept-Encoding: identity`, a `64 KiB` head cap, a `1 MiB` body cap, a 3-header response allowlist, and reject compressed or truncated replies without reflecting upstream header values.

### For Operators
- **Fail-closed credential custody:** Credentials live outside agent context (`credential_file` or `systemd_credential`), are read via descriptor-pinned `std.sys.Fs.read_regular_bounded_fd` into buffers wiped by volatile `std.bytes.Bytes.zeroize`, stay in `linear struct std.crypto.Secret<Vec<u8>>`, and are verified by `bspent check` and `bspent health`.
- **Two-socket privilege split & non-starvation:** Separate `agent.sock` and `admin.sock` (with optional `operator_uid` peer-credential checks) feed a single-reactor `std.sys.Poll`/`TimerHeap`/`Signals` daemon with 1 Authority Owner and 5 fixed outbound lanes (4 agent-eligible + 1 reserved for admin) so caller floods cannot starve `health`, `pause`, `list --admin`, or `resolve`.
- **Explicit ambiguity resolution & audited replacement:** Crashes or timeouts mid-flight fence further writes across restarts until verified against the frozen historical lookup contract (`attempts.route_snapshot_json`) or explicitly reconciled (`bspent resolve --accepted`, `--not-executed`, or continuity-gated `--replace`).
- **Service templates & readiness:** `bspent service --systemd`, `--systemd-user`, and `--launchd` generate hardened service units; Linux systemd units signal `READY=1` / `STOPPING=1` over `NOTIFY_SOCKET`.

### Security & Verification
- **Capability isolation & footprint:** Single self-contained Blood `0.0.22` binary (`~5.2 MB` macOS arm64, `~7.2 MB` Linux x86_64 linking only `libc` and `libm`); `caps: []` and zero FFI on `bspent.core` and `bspent.config`, an explicit 9-symbol POSIX syscall allowlist in `bspent.runtime`, zero `std.Unsafe`, `std.os.sync` (`F_FULLFSYNC` on macOS) for external witnesses, `pkg/bsqlite` hard-linked sidecar rejection, and `tls.looks_like_ipv4` ambiguous numeric IPv4 rejection.
- **Honest pre-alpha Blood scope:** Blood `0.0.22`'s `pkg/tls`, `pkg/tls/io`, `std.crypto`, and `pkg/bsqlite` are pre-alpha and unaudited; `pkg/tls` currently implements classical TLS 1.3 (`X25519` / `P-256`) verified against host system trust roots.
- **Verified release gates:** 54 uncached Blood tests (`pkg/verify` exhaustive BFS/LTL/`refine_out`/symmetry-fold/linearizability/5 bounded DPOR concurrency models + 14 fail-first mutation gates, `@budget(max_heap_allocs: 0)` hot-path proofs, `std.sim.SimHost` disk-crash chaos on real `pkg/bsqlite`, 12-seed blind wire-only stateful fault simulation, and security hardening), 750 seeded property fuzz cases, `--guard=underflow`, multi-threaded `--tsan`, live Linux crash/load qualification, and live HTTPS GitHub API verification.

### Install
- Source (Blood `0.0.22`): `blood build bspent.cli.main --opt z --lto full -o ./bspent`
- Prebuilt archives attached below: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, and `aarch64-apple-darwin`.

### Verify
- Linux archives and SPDX SBOM: `sha256sum -c SHA256SUMS`
- macOS archive: `shasum -a 256 -c bspent-v0.0.1-aarch64-apple-darwin.tar.gz.sha256`
- Build provenance (run once per artifact):
  - `gh attestation verify bspent-v0.0.1-x86_64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.1-aarch64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.1-aarch64-apple-darwin.tar.gz -R tomismeta/bspent`

[README](https://github.com/tomismeta/bspent/blob/v0.0.1/README.md) · [SECURITY](https://github.com/tomismeta/bspent/blob/v0.0.1/SECURITY.md) · [Changelog](https://github.com/tomismeta/bspent/blob/v0.0.1/CHANGELOG.md)
