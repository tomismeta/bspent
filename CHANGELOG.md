# Changelog

All notable changes to `bspent` are documented in this file.

## [v0.0.4] - 2026-12-28

Complete write authority in pure native **Blood `0.0.26`**: validated HTTP `402` business refusals, permanent approval tombstones and caller withdrawal (`withdraw`), explicit non-executed work closeout (`resolve --close`), closed nested JSON object selectors (RFC 6901), implicit-unit sum allowances, unified operator action queues (`list --admin --needs-action`), cursor pagination, three-account custody with fd-free `fchmodat` WAL/SHM tightening, and a clean-break `contract_version: 1` JSON envelope — with zero custom C and zero `std.Unsafe`.

### Action Required
- **Clean-break machine contracts (zero silent migration):** `v0.0.4` uses SQLite `PRAGMA application_id = WFEX` (`1464222808`) + `PRAGMA user_version = 3` (8 `STRICT` tables including `work_tombstones` and persisted `works.(action_basis, attempt_count, local_abort_count)`), `WF-WITNESS-3` external checkpoints binding a unified append-only `(seal_seq, seal_commitment)` chain across tombstones and work closeouts, IPC protocol v4 (`WFNT\x04`, `WFRQ`/`WFRP`), and a `contract_version: 1` JSON envelope (`{contract_version, exit_code, next, error?, retry_after?, data?}` — removing top-level `ok`, `status`, `replayed`, and `directive`; moving `replayed` to `data.replayed`; replacing flat string `error` with `{"code", "message"}`). Existing `v0.0.3` authorities fail closed without modifying durable state; follow the cutover steps in [README.md](https://github.com/tomismeta/bspent/blob/v0.0.4/README.md#upgrading-from-v003).
- **CLI, config & JSON contract deltas from `v0.0.3`:**
  - `resolve --accepted` / `--acceptance-id` are renamed to `--executed` / `--execution-id` (old flags rejected with exit `1`); `[routes.<name>.lookup].acceptance_id_pointer` is renamed to `execution_id_pointer`.
  - Work and attempt states use explicit vocabulary: `dispatched_unverified` → `http_success_validated`, `accepted` → `execution_confirmed` (with `execution_source`: `route_lookup` or `operator_attestation`), `unknown` → `outcome_unknown`, plus new `http_refusal_validated` and `not_executed_closed`.
  - `bspent inspect <work_key>` on an unknown key now exits `3` (`error.code = "not_found"`, `next = "fix_input"`) rather than exiting `0` with `{work: null, approval: null}`.
  - All `bspent list` modes (`--pending-approvals`, `--unresolved`, `--needs-action`, default) emit unified `data.items` (replacing `data.works` and `data.approvals`).
  - Kernel `EACCES` socket/root denials now exit `3` (`error.code = "permission_denied"`, `next = "operator_required"`) instead of exit `2` (`daemon_unavailable`).
  - `bspent deny <ref>` requires non-blank `--reason TEXT`, and `bspent approve` / `bspent resolve` (`--executed`, `--not-executed`, `--close`, `--replace`) require `--confirm` (exit `1`, `invalid_arguments` if omitted).

### For Agents
- **Validated HTTP `402` business refusals (`[routes.<name>.refusal]`):** Routes declaring `statuses = [402]` and exact typed scalar `assert_json` predicates settle matching declines deterministically as `http_refusal_validated` (`exit 3`, `error.code = "upstream_refused"`, `next = "done"`, `data.http_status = 402`, `data.replayed = false` first / `true` on replay, zero unresolved burn, permanent allowance debit, `--replace` refused with `next = "done"`). Non-matching `402` responses remain `outcome_unknown` (exit `4`).
- **Caller withdrawal (`bspent withdraw <work_key> --approval-ref <ref>`):** Original callers can permanently withdraw their own pending approval with exact anti-ABA `approval_ref`, freeing approval buffer capacity immediately while sealing a permanent `withdrawn` tombstone into the witness chain. Repeated identical withdrawals exit `0` (`next: "done"`); resubmitting the key exits `3` (`approval_withdrawn`, `next: "done"`); withdrawing already-admitted work exits `3` (`withdraw_refused`, `next: "inspect"`).
- **Closed nested JSON selectors (RFC 6901) & structured params:** `body_allowed`, `body_required`, `body_bounds`, `work_key_template`, `[allowance.sum]`, and `[routes.<name>.approval].above` now accept precompiled RFC 6901 JSON pointers (e.g. `"/payment/amount"`) on JSON routes with strict closed nested object ownership (undeclared sibling keys inside owned objects rejected). Query/body names support structured syntax (brackets/dots/trailing arrays) and path placeholders allow hyphens.
- **Implicit-unit sum allowances & native reactor settlement:** `[allowance.sum]` supports `implicit_unit` alongside body-field units for homogeneous APIs without an explicit currency field. `bspent call` and `bspent approve --confirm --wait SECS` settle natively in the single-reactor `TimerHeap` without client polling loops.
- **Traffic, rotation & lookup parity fixes:** `401`/`429` no longer count as circuit-breaker success; neutral half-open probes release ownership cleanly; mutations recheck breaker state pre-wire; local replays and read-only admin/agent commands skip rotation probes; triggering callers across `verify_on_change` rotation wait one bounded non-blocking `min_spacing_ms` continuation timer; positive lookup requires exact HTTP `200` and discovers historical contradictions (`disputed`); null mutation receipts are rejected; and delayed echoes of rotated-out credentials are caught via send-time linear `Secret` custody.

### For Operators
- **Unified operator queue & keyset cursor pagination:** `bspent health` reports O(1) maintained `data.actions` counts (`pending_approvals`, `unresolved_works`, `replacement_required`, `blocked_works`, `in_flight`, `retryable_works`) and `data.actions.authority` blockers alongside `credential_rotations_since_start` and `last_binding_verified_unix`. `bspent list --admin --needs-action [--limit N] [--cursor TOKEN]` returns a unified paginated queue across actionable works (including `latest_attempt_ref` for immediate `resolve`) and standalone pending approvals plus `data.authority`. All `list` modes support opaque authority/filter/viewer-bound `--cursor` paging (`{items, next_cursor, has_more}`), and `bspent inspect --admin <work_key> [--cursor TOKEN]` pages evidence in 100-row pages with `peer_uid`-bound cursors.
- **Explicit work closeout (`bspent resolve --not-executed --close` / `--close`):** Operators can atomically confirm non-execution and permanently close a work, or close an already `not_executed` or exclusively `aborted_local` work via standalone `--close`, transitioning it to `not_executed_closed` (`work_closed`, exit `3`, `next: "done"`) and sealing the closeout into the witness chain.
- **Three-account custody, post-TLS custody recheck & fd-free WAL/SHM tightening:** Supports three-account (`0711` root, disjoint `0710` `admin/` & `agent/`, `0660` sockets) and two-UID (`0710`) custody with fail-closed non-`ENOENT` stat checks, exact `0600`/`0400`/`0700`/`S_IFSOCK` mode validation, live custody drift revalidation (including inside the post-TLS pre-wire gate), read-only pre-open SQLite sidecar validation, and fd-free `fstatat` + `fchmodat` WAL/SHM mode tightening after format validation without opening `-shm`.
- **Permanent denials without approval-lane DoS & static header checks:** `bspent deny` writes a permanent tombstone in `work_tombstones` and frees `approvals` buffer space immediately; `bspent check` warns on credential-shaped static header names without printing values; `[target.limits]` enforces explicit upper bounds.

### Security & Verification
- **Pure-Blood `0.0.26` capability isolation:** Zero custom C, zero `std.Unsafe`, `caps: []` on `bspent.core` and `bspent.config`, minimal 10-symbol POSIX syscall allowlist isolated in `runtime/os.blood` (`fchmodat` added for fd-free WAL/SHM tightening), and compile-time `linear struct PendingApproval -> ApprovedDispatch -> AuthorizedDispatch -> WriteTicket -> DispatchedLease` custody forbidding minting on tombstoned, closed, or validated-refusal works.
- **Verified release gates:** 84 uncached Blood tests (`BLOOD_NO_VERDICT_CACHE=1 blood test`), 14 exhaustive `pkg/verify` BFS concurrency, persistence, seal-chain, and breaker models with 46 exact-identity fail-first mutation gates, executable golden contract suites, `@budget(max_heap_allocs: 0)` hot-path proofs, `SimHost` disk-crash chaos, offline real-TLS 1.3 boundary tests, 12-seed blind wire-only fault simulations, real-process `SIGKILL`/`SIGTERM` crash qualification, seeded property fuzzing (`--seeds 0:250`), `--guard=underflow`, multi-threaded `--tsan`, `0` `blood lint` findings, and CI-validated `examples/stripe.toml` and `examples/github.toml`.

### Install
- Source (Blood `0.0.26`): `blood build bspent.cli.main --opt z --lto full -o ./bspent`
- Prebuilt archives attached below: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, and `aarch64-apple-darwin`.

### Verify
- All release archives (Linux + macOS) and SPDX SBOM: `sha256sum -c SHA256SUMS` (or `shasum -a 256 -c SHA256SUMS` on macOS)
- Standalone macOS archive checksum: `shasum -a 256 -c bspent-v0.0.4-aarch64-apple-darwin.tar.gz.sha256`
- Build provenance (run once per artifact):
  - `gh attestation verify bspent-v0.0.4-x86_64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.4-aarch64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.4-aarch64-apple-darwin.tar.gz -R tomismeta/bspent`

[README](https://github.com/tomismeta/bspent/blob/v0.0.4/README.md) · [SECURITY](https://github.com/tomismeta/bspent/blob/v0.0.4/SECURITY.md) · [Changelog](https://github.com/tomismeta/bspent/blob/v0.0.4/CHANGELOG.md)

## [v0.0.3] - 2026-12-26

Consumable HTTP write authority in pure native **Blood `0.0.23`**: optional per-route `body_bounds`, validation-only `work_key_template`, finite non-renewing `[allowance]`, and OS-authenticated two-UID operator `approval` — with clean-break storage, witness, and IPC v3 contracts, zero custom C, and zero `std.Unsafe`.

### Action Required
- **Clean-break machine contracts (zero silent migration):** `v0.0.3` uses SQLite `PRAGMA application_id = WFEX` (`1464222808`) + `PRAGMA user_version = 2` with structural `sqlite_schema` verification across 7 `STRICT` tables, `WF-WITNESS-2` external checkpoints, and IPC protocol v3 (`WFNT\x03`, `WFRQ`/`WFRP`). Existing `v0.0.2` databases, witnesses, and `schema = 1` configs fail closed without modifying durable state. Drain and reconcile existing `v0.0.2` authorities, remove any legacy `schema = 1` key from `target.toml`, and initialize fresh `v0.0.3` target directories via `bspent check && bspent init`.

### For Agents
- **Strict request bounds (`body_bounds`) and key templates (`work_key_template`):** Per-route `min_int`, `max_int`, `max_bytes`, and `enum` bounds enforce strict scalar validation (`body_bound_violation`, exit `1`). Optional validation-only `work_key_template` rules verify caller-supplied `--work-key` values match required request parameters (`work_key_mismatch`, exit `1`) while preserving replay-before-policy precedence (`Phase A`) for already-settled works.
- **Finite, non-renewing `[allowance]`:** Optional `[allowance.admissions]` and homogeneous `[allowance.sum]` ceilings cap cumulative admitted requests and summed integer fields persisted in SQLite (`allowance`). Allowance debits at admission and never refunds or auto-renews; settled replays, reads, pending approvals, and denials consume zero allowance.
- **Approval-aware `call`, `inspect`, and `preview`:** Calls triggering route `approval` freeze the credential-free request without sending HTTP bytes and return exit `2` (`approval_pending`, `next: "inspect"`). `bspent inspect <work_key>` returns a composite work + active approval view (never leaking private operator denial reasons on `agent.sock`). `bspent preview <route> [--work-key KEY]` reports template validation, approval requirement, and proposed allowance debit offline.

### For Operators
- **OS-authenticated two-UID operator approval (`approve`, `deny`, `inspect --approval-ref`, `list --pending-approvals`):** Routes declaring `[routes.<name>.approval]` (`ttl_secs` with optional strict `>` `above` threshold) require non-zero `target.operator_uid` and two-UID `0710` custody in `check`, `init`, and `run`. Operators review frozen credential-free requests via `bspent inspect --approval-ref <ref>` and dispatch verified requests directly from the daemon via `bspent approve <ref> --confirm [--wait SECS]` (or block via `bspent deny <ref> --reason TEXT`, permitted even while `paused`).
- **Live allowance limit tuning & single-pass operational health:** Allowance ceilings live in `target.toml` (only cumulative usage and the pinned sum domain persist in SQLite); adjusting limits and restarting takes effect immediately with zero DB write and without invalidating pending approvals. `bspent health` computes continuity, allowance, and approval metrics in a single prepared SQLite pass and reports `admission_seq`, remaining `allowance`, `approvals` counts/bytes, and `clock_discontinuity`.
- **Monotonic clock safety & drift invalidation:** Backward wall-clock steps exceeding `5` seconds latch `clock_discontinuity` and block admission/approval transitions; `bspent resume` atomically invalidates all retained `'pending'` approval rows (including derived-`expired` rows), clamps future-stamped `'denied'` rows, and resets the high-water clock. Policy, operator, binding, or credential drift invalidates pending approvals cleanly.
- **Diagnostic approval event:** `bspent run` emits non-blocking `bspent event=approval_pending approval_ref=... route=... expires_at_unix=...` on stderr when a new approval is durably created (zero payload, `work_key`, or secret bytes).

### Security & Verification
- **Pure-Blood capability isolation:** Zero custom C, zero `std.Unsafe`, `caps: []` on `bspent.core` and `bspent.config`, unchanged 9-symbol POSIX syscall allowlist in `bspent.runtime`, and compile-time `linear struct PendingApproval -> ApprovedDispatch -> AuthorizedDispatch -> WriteTicket -> DispatchedLease` custody.
- **Verified release gates:** 70 uncached Blood tests (`BLOOD_NO_VERDICT_CACHE=1 blood test`), 10 exhaustive `pkg/verify` concurrency and persistence-phase BFS models with 35 exact-identity fail-first mutation gates, 8 bounded policy/clock/approval proofs, `@budget(max_heap_allocs: 0)` across 11 core evaluators, 160-point `SimHost` disk-crash chaos, 12-seed blind wire-only fault simulation, real-process `SIGKILL` crash qualification, seeded property fuzzing (`--seeds 0:250`), `--guard=underflow`, multi-threaded `--tsan`, `0` `blood lint` findings, and CI-validated `examples/stripe.toml` and `examples/github.toml`.

### Install
- Source (Blood `0.0.23`): `blood build bspent.cli.main --opt z --lto full -o ./bspent`
- Prebuilt archives attached below: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, and `aarch64-apple-darwin`.

### Verify
- Linux archives and SPDX SBOM: `sha256sum -c SHA256SUMS`
- macOS archive: `shasum -a 256 -c bspent-v0.0.3-aarch64-apple-darwin.tar.gz.sha256`
- Build provenance (run once per artifact):
  - `gh attestation verify bspent-v0.0.3-x86_64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.3-aarch64-unknown-linux-gnu.tar.gz -R tomismeta/bspent`
  - `gh attestation verify bspent-v0.0.3-aarch64-apple-darwin.tar.gz -R tomismeta/bspent`

[README](https://github.com/tomismeta/bspent/blob/v0.0.3/README.md) · [SECURITY](https://github.com/tomismeta/bspent/blob/v0.0.3/SECURITY.md) · [Changelog](https://github.com/tomismeta/bspent/blob/v0.0.3/CHANGELOG.md)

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
