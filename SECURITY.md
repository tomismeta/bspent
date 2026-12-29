# Security Model

## Security boundary and limits

Within a surviving local authority, across client retries, daemon crashes (`SIGKILL`), lost responses, network interruptions, clock jumps, and restarts, `bspent` dispatches at most one physical HTTP write request per authorized `(work_key, revision)` for configured HTTP operations.

Four limits bound that guarantee:

- **Wire boundary:** Once request bytes enter the kernel TCP socket or TLS send path (`write_entered`), upstream execution is unknown (`outcome_unknown`) until confirmed by a validated success response (`http_success_validated`), a validated business refusal (`http_refusal_validated`), or independently established via exact HTTP `200` positive lookup or operator attestation (`execution_confirmed`).
- **Local durability:** Relies on POSIX `fsync` / macOS `fcntl(F_FULLFSYNC)` (`std.os.sync`), `pkg/bsqlite` `PRAGMA synchronous = FULL` + `PRAGMA fullfsync = ON`, and the external witness surviving crashes. Simultaneous loss of both target root and witness requires operator reconciliation.
- **Process isolation:** Single-UID deployments enforce configured bounds, allowances, and the write fence mechanically against a *confused* agent, **not** against a *malicious* agent running as the same UID (which can edit `target.toml`, read credentials or SQLite, restart the daemon, or access `admin.sock`). Non-bypassability requires OS-enforced multi-UID custody.
- **Upstream honesty:** `bspent` cannot stop an upstream server from duplicating side effects internally after receiving one HTTP request or returning false responses.

Out-of-scope actors: host `root` / `CAP_DAC_OVERRIDE` / kernel compromise, a compromised controller UID (including in 3-account delegated-operator setups — the controller UID owns SQLite, `target.toml`, credentials, and the external witness), compromised TLS trust roots or malicious upstream servers, simultaneous storage corruption violating `fsync`/`F_FULLFSYNC` across both target root and witness, and wall-clock timestamps near `i64.MAX`.

## Honest dependency scope (pre-alpha Blood `0.0.26`)

`bspent` is implemented in pure native Blood (`0.0.26`) using first-party pure-Blood packages (`toml`, `bsqlite`, `tls`, `tls.io`, `http`, `schedule`, `html` transitive via `http` with `caps: []`, `verify`) and `std` (`std.crypto.Secret`, `std.enc`, `std.json`, `std.sys.*`) with zero custom C code, zero `std.Unsafe`, `caps: []` on `bspent.core` and `bspent.config`, and an explicit 10-symbol POSIX syscall allowlist in `bspent.runtime` (`runtime/os.blood`).

Operators evaluating `bspent` must account for the following facts:

- **Pre-alpha and unaudited Blood stack:** Blood `0.0.26`'s `pkg/tls`, `pkg/tls/io`, `std.crypto`, and `pkg/bsqlite` are pre-alpha components and have not undergone an independent third-party security audit.
- **Classical TLS 1.3 only:** `pkg/tls` implements classical TLS 1.3 (`X25519` / `P-256`) verified against host system trust roots (`tls.TrustStore.system()`). It does not yet implement hybrid post-quantum key exchange.
- **Local survivability assumption:** The at-most-once write fence holds within a surviving local authority (`effects.sqlite3` plus its external monotonic witness file). Destroying both local state and the external witness removes local duplicate protection.

## Accounts, permissions, and sockets

Custody modes:

- **Single-UID (default, root `0700`):** Enforces the duplicate-write fence, route validation, `body_bounds`, closed nested object schemas, `work_key_template`, `[allowance]`, and traffic controls against a confused caller. Does not isolate credentials, `effects.sqlite3`, or `admin.sock` from same-UID processes (`credential_custody: false`, `operator_separation: false`). Cannot be used with route `approval`.
- **Two-UID (root `0710`, owned by `controller:agent_group`):** `agent/` is `0750`, `agent.sock` is `0660`, `target.toml` and `effects.sqlite3` are `0600`, `credential` is `0400`, and `~/.bspent-targets/` is `0700`. The agent group must differ from the controller's effective group, and agent processes must connect with a matching peer GID. OS permissions prevent agent UIDs from opening the database, config, credentials, `admin.sock`, or `~/.bspent-targets/`.
- **Three-account delegated operator (root `0711` or `0710` with disjoint `admin/` `0710` and `agent/` `0710`/`0750`):** Separates the daemon controller UID, an operator UID (`target.operator_uid`), and agent UIDs via disjoint socket directories and OS peer-credential checks. Private authority files (`target.toml`, `credential`, `effects.sqlite3*`, witness) remain readable only by the controller UID, and runtime custody drift is revalidated continuously before witnessed operations.

### Two-UID setup (Linux)

2-account topology (`bspent` is both controller and approving operator; `agent` calls `agent.sock` with primary effective group `bspent-clients`, because `SO_PEERCRED` matches the connecting process's effective GID rather than supplementary groups):

```sh
sudo groupadd --system bspent-clients
sudo useradd --system --home-dir /var/lib/bspent --create-home --shell /usr/sbin/nologin bspent
sudo usermod -aG bspent-clients bspent
sudo usermod -g bspent-clients agent   # or invoke the agent with `sudo -u agent -g bspent-clients ...` / systemd `Group=bspent-clients`
sudo chmod 0711 /var/lib/bspent        # allow agent traversal to /var/lib/bspent/stripe/agent/agent.sock
sudo install -d -o bspent -g bspent-clients -m 0710 /var/lib/bspent/stripe
sudo install -d -o bspent -g bspent -m 0700 /var/lib/bspent/.bspent-targets
sudo install -o bspent -g bspent -m 0600 examples/stripe.toml /var/lib/bspent/stripe/target.toml
sudo install -o bspent -g bspent -m 0400 /path/to/stripe.credential /var/lib/bspent/stripe/credential
# Set target.operator_uid = $(id -u bspent) (or a third dedicated operator UID) and enable [routes.*.approval]
sudo -u bspent bspent --root /var/lib/bspent/stripe check
sudo -u bspent bspent --root /var/lib/bspent/stripe init
```

### Two-UID setup (macOS)

Create dedicated local accounts (`bspentctrl` as controller/operator and `bspentagent` with primary group `bspentclients`, since `getpeereid` checks the connecting process's primary effective GID; add `bspentctrl` to `bspentclients` so the daemon can `chgrp` `agent/`):

```sh
OP_UID=$(id -u bspentctrl)
sudo chmod 0711 /Users/bspentctrl
sudo install -d -o bspentctrl -g bspentclients -m 0710 /Users/bspentctrl/bspent-stripe
sudo install -d -o bspentctrl -g staff -m 0700 /Users/bspentctrl/.bspent-targets
sudo install -o bspentctrl -g staff -m 0600 examples/stripe.toml /Users/bspentctrl/bspent-stripe/target.toml
sudo install -o bspentctrl -g staff -m 0400 /path/to/stripe.credential /Users/bspentctrl/bspent-stripe/credential
# Set operator_uid = $OP_UID in target.toml before check/init
sudo -u bspentctrl bspent --root /Users/bspentctrl/bspent-stripe check
sudo -u bspentctrl bspent --root /Users/bspentctrl/bspent-stripe init
```

### Approval separation, tombstones, and peer authentication

- Peer authentication uses OS kernel credentials (`SO_PEERCRED` on Linux, `getpeereid` on macOS; other platforms are unsupported), matching the connecting process's effective UID and primary effective GID (not supplementary groups). `admin.sock` allows `controller_uid` and optional `operator_uid`; `agent.sock` allows authorized admins and, in multi-UID modes, matching `agent_gid`. Clients verify the daemon's peer UID matches the socket owner before transmitting any frame.
- Any authority with at least one route declaring `[routes.<name>.approval]` fails closed in `bspent check`, `bspent init` (before creating any file/DB/witness), and `bspent run` (before binding sockets or probing) unless:
  1. `target.operator_uid` is explicitly set and non-zero.
  2. Runtime custody is multi-UID (`TwoUid` or `ThreeAccount`) with private `0600`/`0400` config/DB/credential files and a controller-owned `0700` witness anchor directory.
- On approval-bearing authorities, `controller_uid` and `operator_uid` are forbidden from submitting agent-originated mutations over `agent.sock` (`exit 3`, `unauthorized`; reads and `capabilities` remain allowed).
- `bspent approve`, `bspent deny`, and `bspent resolve --replace` on approval-bearing routes require `peer_uid == operator_uid && peer_uid != caller_uid`, enforced in the daemon handler and inside the `BEGIN IMMEDIATE` storage transaction (plus guarded SQL `WHERE` clauses and DDL `CHECK` constraints).
- `bspent withdraw <work_key> --approval-ref <ref>` requires the original `caller_uid` and the exact active `approval_ref` (preventing ABA races across expired/re-submitted approvals). It refuses already-admitted works (`withdraw_refused`, exit `3`).
- Both `bspent deny` and `bspent withdraw` write a permanent row into `work_tombstones`, advance the monotonic witness-bound seal chain (`authority.seal_seq`, `authority.seal_commitment`), and delete the pending row from `approvals` so frozen buffer capacity cannot be exhausted by repeated denials or withdrawals. Disjoint tombstones count against `target.limits.max_work_keys` (bounding durable table growth while the external witness stays a fixed-size checkpoint); size `max_work_keys` accordingly and retire/re-initialize the authority if the key space fills.
- Permanent work closeouts (`bspent resolve --not-executed --close` and standalone `bspent resolve --close` on `not_executed` or exclusively `aborted_local` works) also advance the same witness-bound seal chain and permanently fence future dispatch for that `work_key` (`work_closed`, exit `3`, `next: "done"`).
- On `bspent approve`, the daemon re-verifies the canonical `frozen_request_json` digest (`wf.frozen_request.v1\0`), `policy_digest`, live `binding_fp`, live `credential_fp`, `[allowance]` headroom, and work state inside `BEGIN IMMEDIATE`, atomically deletes the pending approval row, commits the witnessed admission, mints the compile-time linear capability chain (`PendingApproval -> ApprovedDispatch -> AuthorizedDispatch -> WriteTicket -> DispatchedLease`), and dispatches the verified request directly — tombstoned (`work_tombstones`), closed (`not_executed_closed`), and validated-refusal (`http_refusal_validated`) works can never mint `AuthorizedDispatch`, and no transferable agent token is minted.
- Changing authority (credentials, `target.toml`, `effects.sqlite3`, witness, `operator_uid`) relies on OS authentication. No RPC reads, exports, or deletes credentials. Exclusivity cannot be enforced if agents also hold direct provider credentials.
- Target roots are canonicalized with a 100-byte socket path bound, hardened internal opens (`effects.sqlite3`, `credential_file`, `agent/`, `admin/`, and the external witness) reject symlinks (`O_NOFOLLOW`/`O_CLOEXEC`), existing SQLite sidecars (`-wal`/`-shm`/`-journal`) pass a read-only fd-free `fstatat(AT_SYMLINK_NOFOLLOW)` regular-file check before format validation (leaving incompatible databases untouched) and are tightened to `0600` via fd-free `fchmodat` strictly after format validation (never opening/closing `-shm` while SQLite holds POSIX `fcntl` WAL locks), Blood `0.0.26`'s `pkg/bsqlite` rejects hard-linked mutable sidecars, the external witness lives in the `getpwuid_r`-resolved controller home (`~/.bspent-targets/`, exact `0700`), and root identity, SQLite file identity, and witness continuity are verified before every witnessed transition and on `bspent health`.
- Before reading config or credentials, `bspent` sets `umask(0077)`, disables core dumps (`RLIMIT_CORE = 0`), ignores `SIGPIPE`, and sets `PR_SET_DUMPABLE = 0` on Linux. On macOS, attach restrictions rely on SIP and separate user accounts.

## Clock and discontinuity safety

- Approval expiry uses monotonic `effective_now = max(wall_now_unix, durable_clock_high_water_unix, anchor_unix + elapsed_mono_secs)`.
- Every witnessed transition persists `clock_high_water_unix`, including when `approve`, `deny`, or `withdraw` observes an expired approval (preventing post-observation resurrection). Read-only `inspect` and `list` never mutate SQLite.
- A backward wall-clock step exceeding `5` seconds (or a non-positive wall clock) at startup or runtime latches `clock_discontinuity`, refusing ordinary admission, approval creation, consumption, denial, withdrawal, closeout, and operator replacement (`exit 3`, `clock_discontinuity`).
- Running `bspent resume` after correcting the host clock atomically invalidates every retained row whose stored state is `'pending'` (including retained derived-`expired` rows), resets `clock_high_water_unix` to the current wall clock, and clears the latch in one witnessed transition. Permanent tombstones in `work_tombstones` are unaffected by clock recovery.

## Credentials and sensitive data

- Exactly two mutually exclusive at-rest sources are supported under `[target.auth]` (both forbidden with `loopback_relay`): `credential_file` (root-relative basename, regular file, controller-owned, exact `0400` or `0600`, `nlink == 1`, `<= 8 KiB`) and `systemd_credential` (basename read from `$CREDENTIALS_DIRECTORY` without following a final symlink and with no local fallback; `bspent check` reports `unavailable_outside_service` outside the service).
- Secrets require at least 4 bytes (at most one trailing LF/CRLF; no control characters), are read via descriptor-pinned `std.sys.Fs.read_regular_bounded_fd` into a buffer wiped via volatile `std.bytes.Bytes.zeroize`, live in `linear struct std.crypto.Secret<Vec<u8>>` with explicit request-head zeroization, and are redacted from errors and debug output. Outbound senders hold the exact send-time `Secret` across the HTTP exchange so delayed echoes of rotated-out credentials are still detected and rejected. Raw secrets and scheme-specific encodings (Base64 for `basic`; percent-encoded forms for `query_param`; JSON unicode escapes) are rejected if echoed in upstream responses, `work_key`, request JSON, pause reasons, denial reasons, close reasons, or attestation text. Credentials never enter `frozen_request_json` or `inspect --approval-ref`.
- `bspent check` emits non-fatal warnings if static headers under `[target.headers]` or route headers carry likely credential header names (`Authorization`, `Proxy-Authorization`, `Cookie`, `X-API-Key`, `API-Key`, `X-Auth-Token`, `*-token`, `*-secret`, `*-password`, `*-access-key`) without printing values.
- Private operator denial reasons (`bspent deny --reason`) are stored in SQLite and returned only on `admin.sock`, never on `agent.sock`.
- `scheme = "query_param"` requires `allow_query_secret = true`. The secret is attached only to the ephemeral outbound HTTPS request target and never persisted locally, but upstream services and TLS-terminating intermediaries may log request URLs. Prefer `header` or `basic` when supported.
- Work identity binds `(origin, verified_principal, scope)`, decoupled from credential material. Default `rotation_mode = "pause"` pauses on any credential change until `bspent resume`. Opt-in `rotation_mode = "verify_on_change"` verifies the candidate against the pinned principal once before atomically activating it, emits `bspent event=credential_rotated principal=...` on stderr, increments `credential_rotations_since_start`, and invalidates pending approvals (`invalidation_reason = 'credential_drift'`).
- `effects.sqlite3` stores canonical request payloads, frozen route snapshots, permanent tombstones (`work_tombstones`), transient approval records (bounded to `64` live pending, `128` retained, `8 MiB` total frozen bytes, `256 KiB` per row), and selected receipts without automatic work expiry (`max_work_keys` defaults to `100,000`). Protect database files and backups accordingly.
- `bspent run` writes diagnostic stderr lines via non-blocking `<= 512 B` writes as `bspent event=...` (`starting`, `recovered`, `listening`, `lifecycle`, `approval_pending`, `credential_rotated`, `draining`, `stopped`). They omit credentials, request bodies, work keys, receipts, and operator reasons, and are not an audit log.

## Network, storage, and IPC controls

- Outbound TLS uses Blood `0.0.26`'s pure-Blood `pkg/tls` and `pkg/tls/io` (classical TLS 1.3 `X25519` / `P-256`, `tls.TrustStore.system()`). `target.origin` must be canonical `https://host[:port]` with no userinfo, path, query, or fragment; ambiguous numeric IPv4 spellings (hex, octal, shortened quads, all-digit trailing labels) are rejected offline in `target.toml` validation, before DNS resolution (`tls.looks_like_ipv4`), and inside `tls.ServerName.parse`.
- Loopback, RFC 1918 private, link-local, CGNAT, multicast, unspecified, and IPv6 ULA/mapped ranges are blocked pre-connect and re-verified on the connected peer address via kernel `getpeername` before TLS or HTTP bytes leave the host (unless explicit `loopback_relay` is configured).
- Transport enforces HTTP/1.1 only, zero redirects, zero automatic retries, `Accept-Encoding: identity` (rejecting compressed responses), a 32 KiB response head cap, and a 1 MiB response body cap. All mutations, non-`safe_read` reads, identity probes, and positive lookups run strictly single-shot (`Connection: close`). Explicitly declared `safe_read = true` routes may reuse a bounded (`<= 2`, 15 s idle TTL) `linear struct SafeReadPool` keyed by full destination + authority `binding_epoch`, requiring unambiguous HTTP/1.1 framing with zero surplus bytes, zero automatic retries on broken sockets, and immediate invalidation on pause, resume/rotation, credential drift, or shutdown. Truncated or oversized mutation responses settle as `outcome_unknown` while preserving rate-limit headers.
- Request validation enforces strict RFC 8259 duplicate-key rejection, depth cap `32`, closed nested object ownership on RFC 6901 pointer schemas (rejecting undeclared sibling keys), and typed scalar validation on `[routes.*.refusal]` and `assert_json`.
- Storage uses SQLite `PRAGMA application_id = 1464222808` (`WFEX`), `PRAGMA user_version = 3`, 8 `STRICT` tables (`authority`, `allowance`, `works`, `approvals`, `work_tombstones`, `attempts`, `evidence`, `traffic_state`), and exact `sqlite_schema` structural verification before WAL activation (leaving mismatched databases untouched), paired with external `WF-WITNESS-3` checkpoints covering `authority` (including the append-only `seal_seq` / `seal_commitment` chain over tombstones and closeouts), `allowance`, and `approvals` with chained `prev_witness_digest`. Startup verifies the full seal chain streaming in O(1) memory before accepting the witness.
- Compile-time single-use linear capabilities (`PendingApproval -> ApprovedDispatch -> AuthorizedDispatch -> WriteTicket -> DispatchedLease`, with `AuthorizedDispatch` minting restricted module-privately inside `runtime/store.blood` after durable witness persistence) guard mutation dispatch paths; durable SQLite `IMMEDIATE` admission and atomic external witness persistence strictly precede HTTP dispatch, followed by a final pre-send gate (including post-TLS immediately before HTTP byte 0) checking storage fault, drain state, live multi-account custody, origin, lifecycle, binding epoch, credential generation, clock discontinuity, circuit breaker, and active traffic restrictions.
- IPC uses a server-first binary preface (`WFNT\x04`, `WFRQ`/`WFRP` markers) with monotonic deadlines, `contract_version: 1` JSON envelopes, opaque authority/filter/viewer-bound keyset cursors (`invalid_cursor`, exit `1`), and bounded frames (`256 KiB` default, `1 MiB` max request; `1.5 MiB` max reply, with bounded recovery-identity fallbacks). `agent.sock` and `admin.sock` run separate bounded connection counters, byte budgets, and a single-threaded `std.sys.Poll`/`TimerHeap`/`Signals` reactor feeding 1 serialized Authority Owner + 5 fixed outbound lanes (4 agent-eligible + 1 reserved for admin) so saturated callers cannot starve operator calls.

## Running the service

- **File descriptors (`RLIMIT_NOFILE`):** Size open-file limits for both independent IPC pools (`max_connections` on `agent.sock`, `max(max_connections, 8)` on `admin.sock`), outbound sockets, SQLite WAL files, the witness, and listeners. Descriptor exhaustion during continuity checks latches `storage_fault` without dispatching writes; raise the limit, restart, and inspect `bspent health` before resuming.
- **systemd templates (requires systemd `>= 242`):** Both `--systemd` and `--systemd-user` use `Type=notify` (`NotifyAccess=main`), signaling `READY=1` only after `agent.sock` and `admin.sock` are bound and listening (including when `unbound` or `paused`) and `STOPPING=1` on graceful drain. `--systemd` emits `User=bspent`, `Group=bspent-ops`, and `SupplementaryGroups=bspent-clients`, plus `/var/lib/bspent/.bspent-targets`; create the `bspent-ops` system group (`sudo groupadd --system bspent-ops`) before starting the unmodified unit, or adjust `Group=` in the generated unit to match your controller's primary group. `--systemd-user` is single-UID only (duplicate-write fence against a confused caller; no isolation from same-UID processes).
- **launchd template:** Uses `KeepAlive` and documents multi-UID account settings in comments; it does not set `UserName`/`GroupName` or a persistent stderr log path automatically.
- **Shutdown:** `SIGTERM`/`SIGINT` wake the reactor immediately, stop new admissions, unlink sockets, and drain active senders and IPC handlers up to `shutdown_grace_ms` (`1..=25000`; templates set `35s` stop timeout). Interrupted `admitted` attempts recover as `outcome_unknown` on restart. Forced `SIGKILL` does not emit a final lifecycle record.

## Authority backup

1. Pause admission (`bspent pause --reason backup`) and wait for active senders to settle.
2. Record `canonical_root` from `bspent check`, and `authority_uuid` and `admission_seq` from `bspent health`.
3. Stop the daemon cleanly (`SIGTERM`) and prevent automatic restart during the backup.
4. Capture a consistent SQLite backup (post-clean-shutdown checkpointed `effects.sqlite3` copy or `sqlite3 .backup`) and copy the matching witness file from `~/.bspent-targets/`.
5. Store backups with the same confidentiality and access controls as the target root; keep credentials separate from operational logs.

## Authority recovery

**Stale-pair warning:** A matching database and external witness prove consistency between those two files, not freshness. Restoring an older matching pair can silently erase knowledge of later dispatches, allowance usage, tombstones, or closeouts.

- Never run the original authority and a restored copy concurrently, and keep callers isolated until recovery completes.
- Preserve any surviving newer external witness; never delete or fabricate a witness to bypass a continuity error (`witness continuity mismatch`).
- Restore the target directory at its original canonical path with controller ownership and `0700`/`0710` permissions (`target.toml` and `effects.sqlite3` `0600`).
- After startup, run `bspent health`, `bspent list --admin --needs-action`, and `bspent list --pending-approvals`, reconcile any uncertain operations against the upstream provider, and run `bspent resume` only after reconciliation.

## Verification

- **State-machine, policy, seal-chain, and concurrency proofs (`core/write_fence_spec_tests.blood`, `core/core_laws_tests.blood`):** Exhaustive `pkg/verify` BFS safety, two-artifact and `WF-WITNESS-3` seal-chain persistence-phase BFS proofs, Tarjan LTL liveness, output-aware `refine_out` conformance, symmetry-folded multi-work proof, Wing–Gong linearizability, 14 exhaustive `verify.Model` concurrency/persistence/seal/breaker proofs, bounded C1–C4 and v0.4.0 policy/clock/approval proofs, and 46 exact-identity fail-first mutation gates.
- **Executable golden contract & v0.4.0 parity suites (`cli/cli_tests.blood`, `runtime/v040_parity_tests.blood`):** Pins the `contract_version: 1` envelope, CLI grammar, RFC 6901 closed nested pointer ownership, structured params, implicit-unit allowances, validated `402` refusals, evidence lattice, disposition/`action_basis` matrix, closeouts, caller withdrawals, 140-denial non-DoS tombstones, 215-work cursor pagination, breaker `401`/`429` & half-open probe release, lazy rotation with bounded continuation, send-time old-secret echo rejection, and three-account custody + fd-free `fchmodat` WAL/SHM tightening.
- **Real TLS 1.3 & SQLite boundary tests (`runtime/runtime_tests.blood`):** Offline real TLS 1.3 `close_notify` vs raw TCP EOF truncation, partial ciphertext EOF, real `SafeReadPool` eviction & `peer_closed()` rejection, differential send-backpressured `POLLIN | POLLOUT` readiness, `Retry-After` HTTP-date ceiling rounding, isolated `StoreRefusal` vs `ENOSPC` storage-fault recovery, and strict `idx_works_updated` tied-timestamp ordering.
- **Deterministic disk-crash chaos (`runtime/runtime_tests.blood`):** Real `pkg/bsqlite` 8-table `STRICT` WAL ledger under `std.sim.SimHost` simulated power-loss crashes, `EIO`, `ENOSPC`, subsector tears, approval crash boundaries, witness repair, orphan recovery, and backward wall-clock jumps.
- **Stateful fault simulator & real-process crash checks (`runtime/stateful_sim_tests.blood`):** Seeded randomized sequences over SQLite, external witness, seal chain, bounds, templates, allowances, approvals, withdrawals, closeouts, restarts, concurrent lookup races, `429 Retry-After` persistence, historical lookup contracts, and shutdown draining against a wire-only mock upstream.
- **Property fuzzing, allocation budgets & sanitizers:** `@budget(max_heap_allocs: 0)` on core hot-path evaluators, seeded property fuzzing (`--seeds 0:250`), `--guard=underflow`, and multi-threaded `--tsan`.

Source-checkout verification commands (Blood `0.0.26`):

```sh
blood check --all-errors
blood lint core/ config/ runtime/ cli/
BLOOD_NO_VERDICT_CACHE=1 blood test
blood test -k "fuzz:" --seeds 0:250
blood test --guard=underflow
blood test -k "transport: vectored" --tsan
```

Bundled examples (`examples/github.toml`, `examples/stripe.toml`) are locally schema- and fixture-validated; local tests do not establish live third-party provider compatibility.
