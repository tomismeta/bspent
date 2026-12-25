# Security Model

## Security boundary and limits

Within a surviving local authority, across client retries, daemon crashes (`SIGKILL`), lost responses, network interruptions, clock jumps, and restarts, `bspent` dispatches at most one physical HTTP write request per authorized `(work_key, revision)`.

Four limits bound that guarantee:

- **Wire boundary:** Once request bytes enter the kernel TCP socket or TLS send path (`write_entered`), upstream execution is unknown until confirmed by a validated response (`dispatched_unverified`) or independently established via positive lookup or operator attestation (`accepted`).
- **Local durability:** Relies on POSIX `fsync` / macOS `fcntl(F_FULLFSYNC)` (`std.os.sync`), `pkg/bsqlite` `PRAGMA synchronous = FULL` + `PRAGMA fullfsync = ON`, and the external witness surviving crashes. Simultaneous loss of both target root and witness requires operator reconciliation.
- **Process isolation:** Single-UID deployments share OS privileges between caller and daemon.
- **Upstream honesty:** `bspent` cannot stop an upstream server from duplicating side effects internally after receiving one HTTP request or returning false responses.

Out-of-scope actors: host `root` / `CAP_DAC_OVERRIDE` / kernel compromise, compromised TLS trust roots or malicious upstream servers, simultaneous storage corruption violating `fsync`/`F_FULLFSYNC` across both target root and witness, and wall-clock timestamps near `i64.MAX`.

## Honest dependency scope (pre-alpha Blood `0.0.23`)

`bspent` is implemented in pure native Blood (`0.0.23`) using first-party pure-Blood packages (`toml`, `bsqlite`, `tls`, `tls.io`, `http`, `schedule`, `html` transitive via `http` with `caps: []`, `verify`) and `std` (`std.crypto.Secret`, `std.enc`, `std.json`, `std.sys.*`) with zero custom C code, zero `std.Unsafe`, `caps: []` on `bspent.core` and `bspent.config`, and an explicit 9-symbol POSIX syscall allowlist in `bspent.runtime`.

Operators evaluating `bspent` must account for the following facts:

- **Pre-alpha and unaudited Blood stack:** Blood `0.0.23`'s `pkg/tls`, `pkg/tls/io`, `std.crypto`, and `pkg/bsqlite` are pre-alpha components and have not undergone an independent third-party security audit.
- **Classical TLS 1.3 only:** `pkg/tls` implements classical TLS 1.3 (`X25519` / `P-256`) verified against host system trust roots (`tls.TrustStore.system()`). It does not yet implement hybrid post-quantum key exchange.
- **Local survivability assumption:** The at-most-once write fence holds within a surviving local authority (`effects.sqlite3` plus its external monotonic witness file). Destroying both local state and the external witness removes local duplicate protection.

## Accounts, permissions, and sockets

Custody modes:

- **Single-UID (default, root `0700`):** Enforces the duplicate-write fence, route validation, and traffic controls. Does not isolate credentials, `effects.sqlite3`, or `admin.sock` from same-UID processes (`credential_custody: false`, `operator_separation: false`).
- **Two-UID (root `0710`, owned by `controller:agent_group`):** `agent/` is `0750`, `agent.sock` is `0660`, `target.toml` and `effects.sqlite3` are `0600`, and `credential` is `0400`. The agent group must differ from the controller's effective group, and agent processes must connect with a matching peer GID. OS permissions prevent agent UIDs from opening the database, credentials, `admin.sock`, or `~/.bspent-targets/`.

Access and filesystem rules:

- Peer authentication uses OS kernel credentials (`SO_PEERCRED` on Linux, `getpeereid` on macOS; other platforms are unsupported). `admin.sock` allows `controller_uid` and optional `operator_uid`; `agent.sock` allows authorized admins and, in two-UID mode, matching `agent_gid`. Clients verify the daemon's peer UID matches the socket owner before transmitting any frame.
- When `operator_uid` differs from `controller_uid`, `admin/` is `0710` and `admin.sock` is `0660` (group-owned by the controller's primary group); delegated operators must also have filesystem traversal to the socket, and separation holds only if agents run under a different UID.
- Changing authority (credentials, `target.toml`, `effects.sqlite3`, witness, `operator_uid`) relies on OS authentication. No RPC reads, exports, or deletes credentials. Exclusivity cannot be enforced if agents also hold direct provider credentials.
- Run `bspent check` as the controller before `bspent init`. World-accessible roots such as `0755` exit `1` (and report `needs_operator` in `health`). Passing `check` does not verify remote identity or prove two-UID isolation.
- Target roots are canonicalized with a 100-byte socket path bound, hardened internal opens (`effects.sqlite3`, `credential_file`, `agent/`, `admin/`, and the external witness) reject symlinks (`O_NOFOLLOW`/`O_CLOEXEC`), Blood `0.0.23`'s `pkg/bsqlite` rejects hard-linked mutable sidecars (`-shm`, `-wal`, `-journal`), the external witness lives in the `getpwuid_r`-resolved controller home (`~/.bspent-targets/`, `0700`), and root identity, SQLite file identity, and witness continuity are verified before every admission, replacement, and on `bspent health`.
- Before reading config or credentials, `bspent` sets `umask(0077)`, disables core dumps (`RLIMIT_CORE = 0`), ignores `SIGPIPE`, and sets `PR_SET_DUMPABLE = 0` on Linux. On macOS, attach restrictions rely on SIP and separate user accounts.

## Credentials and sensitive data

- Exactly two mutually exclusive at-rest sources are supported under `[target.auth]` (both forbidden with `loopback_relay`): `credential_file` (root-relative basename, regular file, controller-owned, exact `0400` or `0600`, `nlink == 1`, `<= 8 KiB`) and `systemd_credential` (basename read from `$CREDENTIALS_DIRECTORY` without following a final symlink and with no local fallback; `bspent check` reports `unavailable_outside_service` outside the service).
- Secrets require at least 4 bytes (at most one trailing LF/CRLF; no control characters), are read via descriptor-pinned `std.sys.Fs.read_regular_bounded_fd` into a buffer wiped via volatile `std.bytes.Bytes.zeroize`, live in `linear struct std.crypto.Secret<Vec<u8>>` with explicit request-head zeroization, and are redacted from errors and debug output. When a credential is loaded in daemon memory, raw secret values and scheme-specific encodings (Base64 for `basic`; percent-encoded forms for `query_param`; JSON unicode escapes) are rejected if echoed in upstream responses, `work_key`, request JSON, pause reasons, or attestation text; unbound or paused targets without a loaded credential cannot check echoes, so never place secrets in those inputs. Upstream response headers are discarded except `Retry-After`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`.
- `scheme = "query_param"` requires `allow_query_secret = true`. The secret is attached only to the ephemeral outbound HTTPS request target and never persisted locally, but upstream services and TLS-terminating intermediaries may log request URLs. Prefer `header` or `basic` when supported.
- Work identity binds `(origin, verified_principal, scope)`, decoupled from credential material. Default `rotation_mode = "pause"` pauses on any credential change until `bspent resume`. Opt-in `rotation_mode = "verify_on_change"` (requiring `identity_path` and `identity_pointer`) verifies the candidate against the pinned principal once before atomically activating it; same principal does not guarantee identical OAuth scopes or permissions, and in-flight senders never rotate-and-retry on HTTP 401.
- `effects.sqlite3` stores canonical request payloads, frozen historical route lookup contracts (`attempts.route_snapshot_json`), and selected receipts without automatic expiry (`max_work_keys` defaults to `100,000`). Protect database files and backups accordingly.
- `bspent run` writes lifecycle records to stderr via non-blocking `<= 512 B` writes as `bspent event=...` containing only lifecycle state, readiness, orphan recovery counts, or drain outcome. They omit credentials, request bodies, work keys, receipts, and operator reasons. Startup errors may name filesystem paths. Lifecycle records are not an audit log.

## Network and dispatch controls

- Outbound TLS uses Blood `0.0.23`'s pure-Blood `pkg/tls` and `pkg/tls/io` (classical TLS 1.3 `X25519` / `P-256`, `tls.TrustStore.system()`). `target.origin` must be canonical `https://host[:port]` with no userinfo, path, query, or fragment; ambiguous numeric IPv4 spellings (hex, octal, shortened quads, all-digit trailing labels) are rejected offline in `target.toml` validation, before DNS resolution (`tls.looks_like_ipv4`), and inside `tls.ServerName.parse`.
- Loopback, RFC 1918 private, link-local, CGNAT, multicast, unspecified, and IPv6 ULA/mapped ranges are blocked pre-connect and re-verified on the connected peer address via kernel `getpeername` before TLS or HTTP bytes leave the host (unless explicit `loopback_relay` is configured).
- Transport enforces HTTP/1.1 only, zero redirects, zero automatic retries, no gzip decompression, a 64 KiB response head cap, and a 1 MiB response body cap. All mutations, non-`safe_read` reads, identity probes, and positive lookups run strictly single-shot (`Connection: close`). Explicitly declared `safe_read = true` routes may reuse a bounded (`<= 2`, 15 s idle TTL) `linear struct SafeReadPool` keyed by full destination + authority `binding_epoch`, requiring unambiguous HTTP/1.1 framing with zero surplus bytes, zero automatic retries on broken sockets, and immediate invalidation on pause, resume/rotation, credential drift, or shutdown. Truncated or oversized mutation responses settle as `unknown` while preserving rate-limit headers; read size rejections do not trip the circuit breaker.
- Compile-time linear capability enforcement requires consuming `AuthorizedDispatch -> WriteTicket -> DispatchedLease` on every mutation dispatch path; durable SQLite `IMMEDIATE` admission and atomic external witness persistence strictly precede HTTP dispatch. Origin mismatch blocks all credential-bearing outbound requests. Per-work reconciliation locking prevents overlapping `resolve` operations on the same work, and `--replace` verifies continuity, `storage_fault`, full preflight, and durable `replacement_authorized` audit evidence before admitting a replacement revision.
- IPC uses a server-first binary preface (`WFV2`/`WFQ2`, schema `2`) with monotonic deadlines and bounded frames (`256 KiB` default, `1 MiB` max request; `1.5 MiB` max reply) so overload and shutdown reject before client submission (`exit 2`, not `exit 4`). `agent.sock` and `admin.sock` run separate bounded connection counters, byte budgets, and a single-threaded `std.sys.Poll` reactor feeding 1 serialized Authority Owner + 5 fixed outbound lanes (4 agent-eligible + 1 reserved for admin) so saturated callers cannot starve operator `health`, `pause`, or `resolve` calls.
- Rate-limit restrictions use `max(wall_clock, monotonic)` with restart-durable `:mono=<secs>` markers for invalid-clock restrictions reconciled on valid wall clock; runtime wall-clock discontinuities fail closed on persistence fault (`ClockGate`) and recheck pre-wire after `min_spacing_ms` pacing; circuit breakers use authority-UUID-salted deterministic stagger and rebase on restart. Post-dispatch persistence faults latch `storage_fault`, pause admission, overlay affected `Admitted` rows as `Unknown` across all read/admission/list/health views, and fail closed until restart.

## Running the service

- **File descriptors (`RLIMIT_NOFILE`):** Size open-file limits for both independent IPC pools (`max_connections` on `agent.sock`, `max(max_connections, 8)` on `admin.sock`), outbound sockets, SQLite WAL files, the witness, and listeners. Descriptor exhaustion during continuity checks latches `storage_fault` without dispatching writes; raise the limit, restart, and inspect `bspent health` before resuming.
- **systemd templates (requires systemd `>= 242`):** Both `--systemd` and `--systemd-user` use `Type=notify` (`NotifyAccess=main`), signaling `READY=1` only after `agent.sock` and `admin.sock` are bound and listening (including when `unbound` or `paused`) and `STOPPING=1` on graceful drain; unusually high `request_timeout_ms` values may require a matching `TimeoutStartSec`. `--systemd` assumes `bspent`, `bspent-ops`, and `bspent-clients` accounts/groups and a writable `/var/lib/bspent/.bspent-targets` matching the `bspent` user's home (`ProtectHome=yes` makes a home-directory target unsuitable for the unmodified unit). `--systemd-user` targets unprivileged single-UID user services (duplicate-write fence only, no credential or operator isolation from same-UID processes; filesystem ownership and permissions determine custody, and persistence across logout depends on `loginctl enable-linger`).
- **launchd template:** Uses `KeepAlive` and documents multi-UID account settings in comments; it does not set `UserName`/`GroupName` or a persistent stderr log path automatically.
- **Shutdown:** `SIGTERM`/`SIGINT` stop new admissions, unlink sockets, and drain active senders and IPC handlers up to `shutdown_grace_ms` (`1..=25000`; templates set `35s` stop timeout). Interrupted `admitted` attempts recover as `unknown` on restart. Forced `SIGKILL` does not emit a final lifecycle record.

## Authority backup

1. Pause admission (`bspent pause --reason backup`) and wait for active senders to settle.
2. Record `canonical_root` from `bspent check`, and `authority_uuid` and `dispatch_seq` from `bspent health`.
3. Stop the daemon cleanly (`SIGTERM`) and prevent automatic restart during the backup.
4. Capture a consistent SQLite backup (post-clean-shutdown checkpointed `effects.sqlite3` copy or `sqlite3 .backup`) and copy the matching witness file from `~/.bspent-targets/`.
5. Store backups with the same confidentiality and access controls as the target root; keep credentials separate from operational logs.

## Authority recovery

**Stale-pair warning:** A matching database and external witness prove consistency between those two files, not freshness. Restoring an older matching pair can silently erase knowledge of later dispatches.

- Never run the original authority and a restored copy concurrently, and keep callers isolated until recovery completes.
- Preserve any surviving newer external witness; never delete or fabricate a witness to bypass a continuity error (`witness.dispatch_seq > db.dispatch_seq` or UUID mismatch).
- Restore the target directory at its original canonical path with controller ownership and `0700`/`0710` permissions (`target.toml` and `effects.sqlite3` `0600`).
- After startup, run `bspent health` and `bspent list --admin --unresolved`, reconcile any uncertain or unverified recent operations against the upstream provider, and run `bspent resume` only after reconciliation.

## Verification

- **Formal proofs (`core/write_fence_spec_tests.blood`):** Exhaustive `pkg/verify` BFS safety, two-artifact persistence-phase BFS proof, Tarjan LTL liveness, output-aware `refine_out` conformance, symmetry-folded multi-work proof, Wing–Gong linearizability, 6 exhaustive `verify.Model` concurrency proofs, exhaustive policy proofs, and 26 exact-identity fail-first mutation gates (8 core/breaker + 1 linearizability + 8 persistence-phase + 9 concurrency).
- **Real TLS 1.3 & SQLite boundary tests (`runtime/runtime_tests.blood`):** Offline real TLS 1.3 `close_notify` vs raw TCP EOF truncation, partial ciphertext EOF, real `SafeReadPool` eviction & `peer_closed()` rejection, differential send-backpressured `POLLIN | POLLOUT` readiness, `Retry-After` HTTP-date ceiling rounding, isolated `StoreRefusal` vs `ENOSPC` storage-fault recovery, and strict `idx_works_updated` tied-timestamp ordering.
- **Deterministic disk-crash chaos (`runtime/runtime_tests.blood`):** Real `pkg/bsqlite` WAL ledger under `std.sim.SimHost` simulated power-loss crashes, `EIO`, `ENOSPC`, subsector tears, witness repair, orphan recovery, and backward wall-clock jumps.
- **Stateful fault simulator (`runtime/stateful_sim_tests.blood`):** Seeded randomized sequences over SQLite, external witness, restarts, concurrent lookup races, `429 Retry-After` persistence, historical lookup contracts, and shutdown draining against a wire-only mock upstream.
- **Property fuzzing, allocation budgets & sanitizers:** `@budget(max_heap_allocs: 0)` on 10 core hot-path ops, seeded property fuzzing (`--seeds 0:250`), `--guard=underflow`, and multi-threaded `--tsan`.

Source-checkout verification commands (Blood `0.0.23`):

```sh
blood check --all-errors
blood lint core/ config/ runtime/ cli/
BLOOD_NO_VERDICT_CACHE=1 blood test
blood test -k "fuzz:" --seeds 0:250
blood test --guard=underflow
blood test -k "transport: vectored" --tsan
```

Bundled examples (`examples/github.toml`, `examples/stripe.toml`) are locally schema- and fixture-validated; local tests do not establish live third-party provider compatibility.
