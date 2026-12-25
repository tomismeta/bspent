# bspent

[![Release](https://img.shields.io/github/v/release/tomismeta/bspent?label=release&color=7f1d1d)](https://github.com/tomismeta/bspent/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/tomismeta/bspent/ci.yml?branch=main&label=CI&color=2563eb)](https://github.com/tomismeta/bspent/actions/workflows/ci.yml)
[![Blood: 0.0.23](https://img.shields.io/badge/Blood-0.0.23-dc1f3a)](./workspace.blood)
[![License: MIT](https://img.shields.io/badge/license-MIT-6f42c1)](./LICENSE)

> Experimental pure-[Blood](https://github.com/anomalyco/blood) (`0.0.23`) rewrite of [spent](https://github.com/tomismeta/spent) — use [spent](https://github.com/tomismeta/spent) for production workloads.

Local **API write boundary for agents**, implemented in pure native **Blood (`0.0.23`)** with zero custom C code and zero `std.Unsafe`. Each write carries a `work_key` from your **tool harness** and goes out **at most once**, even on APIs with no native idempotency support. If the outcome is uncertain, the **attempt is spent** and blocked from retrying until resolved.

- **Retry without repeating a write:** Mutations commit to `effects.sqlite3` (pure-Blood `pkg/bsqlite`, WAL, `synchronous = FULL`, `fullfsync = ON`) and an external monotonic witness (`std.os.sync` / macOS `F_FULLFSYNC`) before minting a compile-time `linear struct WriteTicket -> DispatchedLease`. Settled successes replay locally; altered intent under the same `work_key` is refused. Your tool harness owns and reuses the `work_key` (a fresh key is treated as new work).
- **Stop on uncertainty:** Crashes, dropped connections, and invalid or truncated responses settle as `unknown` across restarts. Re-dispatch stays blocked until lookup or an operator confirms the outcome, or confirms non-execution and authorizes a replacement.
- **Grant routes, not credentials:** Agents call only declared routes on one pinned HTTPS origin with typed parameters, rate limits, and circuit breakers. Two-UID mode isolates API keys and state from agents; single-UID mode is for local testing and enforces the write fence only.
- **Automate the next decision:** Operational commands return compact JSON with exit codes `0`–`4` and a closed `next` action: `done`, `inspect`, `retry_same_request`, `fix_input`, `operator_required`.

*Scope:* At most one physical HTTP write dispatch per authorized `(work_key, revision)` within one surviving local authority. Not exactly-once execution or upstream deduplication. Direct outbound HTTPS verified against the host system trust store (no ambient HTTP proxy or TLS-MITM interception).

## Honest security scope (pre-alpha Blood stack)

`bspent` is built on Blood `0.0.23` and its first-party pure-Blood packages (`toml`, `bsqlite`, `tls`, `tls.io`, `http`, `schedule`, `html` transitive via `http` with `caps: []`, `verify`) plus `std` (`std.crypto.Secret`, `std.enc`, `std.json`, `std.sys.*`).

- **Pre-alpha / unaudited libraries:** Blood `0.0.23`'s `pkg/tls`, `pkg/tls/io`, `std.crypto`, and `pkg/bsqlite` are pre-alpha components and have not undergone an independent third-party security audit.
- **Classical TLS 1.3 only:** `pkg/tls` implements classical TLS 1.3 (`X25519` / `P-256`) verified against the host system trust store (`tls.TrustStore.system()`). It does not yet implement hybrid post-quantum key exchange.
- **Single-UID vs. two-UID custody:** Running `bspent` under the same UID as callers enforces the duplicate-write fence only; it does not isolate credentials or `admin.sock` from same-UID processes. Use a dedicated controller account (`User=bspent`, `Group=bspent-ops`, `SupplementaryGroups=bspent-clients`) for OS-enforced separation.

See [SECURITY.md](SECURITY.md) for the full trust model and limitations.

## Quick start

Download a prebuilt release archive for your platform (`aarch64-apple-darwin`, `x86_64-unknown-linux-gnu`, or `aarch64-unknown-linux-gnu`) from [GitHub Releases](https://github.com/tomismeta/bspent/releases/latest) — a single self-contained native binary linking only OS `libc` (no Blood toolchain, `libsqlite3`, or `libssl` required):

```sh
# macOS (Apple Silicon)
TARGET="aarch64-apple-darwin"
curl -fsSLO "https://github.com/tomismeta/bspent/releases/download/v0.0.2/bspent-v0.0.2-${TARGET}.tar.gz"
curl -fsSLO "https://github.com/tomismeta/bspent/releases/download/v0.0.2/bspent-v0.0.2-${TARGET}.tar.gz.sha256"
shasum -a 256 -c "bspent-v0.0.2-${TARGET}.tar.gz.sha256"
tar -xzf "bspent-v0.0.2-${TARGET}.tar.gz"
cd "bspent-v0.0.2-${TARGET}"
```

On Linux (`TARGET="x86_64-unknown-linux-gnu"` or `"aarch64-unknown-linux-gnu"`), download `SHA256SUMS` instead and verify with `grep "bspent-v0.0.2-${TARGET}.tar.gz" SHA256SUMS | sha256sum -c -`.

Place `./bspent` on your `PATH` (each archive bundles `bspent` and `examples/`). To build from a source checkout instead with **Blood `0.0.23`** (pinned in [workspace.blood](workspace.blood) and [package.lock](package.lock)):

```sh
blood build bspent.cli.main --opt z --lto full -o ./bspent
```

### 1. Operator setup (Stripe test mode)

This Stripe test-mode walkthrough uses [examples/stripe.toml](examples/stripe.toml) with zero placeholder edits: it creates one unconfirmed PaymentIntent, replays the same request locally, and refuses a changed amount. Single-UID mode is for local testing and enforces the write fence only; see [SECURITY.md](SECURITY.md) for two-UID credential isolation.

```sh
export BSPENT_ROOT="$HOME/bspent-stripe-test"
mkdir -m 0700 "$BSPENT_ROOT"
install -m 0600 examples/stripe.toml "$BSPENT_ROOT/target.toml"
```

Store a standard Stripe **test-mode** secret key (`sk_test_...`, required for `GET /v1/account`) with a trailing colon for HTTP Basic auth (a single trailing newline is also accepted). Keep separate target roots for test and live modes (`/v1/account` binds the account ID, not the mode):

```sh
(umask 077 && read -rs K && printf '%s:' "$K" > "$BSPENT_ROOT/credential" && unset K)
chmod 0400 "$BSPENT_ROOT/credential"
```

Review `$BSPENT_ROOT/target.toml` and remove any route you do not intend to authorize. Validate offline and initialize the target authority once, then run the daemon in the foreground:

```sh
bspent check && bspent init
bspent run
```

`check` is offline (verifies config, credential readability, canonical socket path `<= 100` bytes, and root permissions; a world-accessible directory such as `0755` fails with exit `1`). `init` creates `effects.sqlite3` and the external witness under `~/.bspent-targets/` in `unbound` state without reading the credential. Keep `bspent run` separate from `init` so restarting the daemon does not re-run `init`.

In a second terminal, verify the remote account binding and enable requests:

```sh
export BSPENT_ROOT="$HOME/bspent-stripe-test"
bspent resume
```

### 2. Agent API calls

Export `BSPENT_ROOT` (or pass `--root DIR`) in the caller's environment, then discover routes, schemas, and exit codes:

```sh
bspent capabilities
```

Call a read route (no `--work-key`; returns the full validated JSON response in `data.body` without writing work rows to SQLite; Stripe accepts `limit` `1..=100`):

```sh
bspent call list_payment_intents --json '{"limit":5}'
```

Call a mutation route (requires a durable `--work-key`; `2500` is `$25.00` USD in smallest currency unit and creates a PaymentIntent without charging or confirming; on `form_urlencoded` routes, bracketed keys like `metadata[order_id]` must stay scalar and nested objects are refused with `fix_input`):

```sh
bspent call create_payment_intent \
  --work-key "stripe:acct-example:test:payment:order-42:g1" \
  --json '{"amount":2500,"currency":"usd","metadata[order_id]":"order-42"}'
```

Successful first call (sends one HTTP `POST` with a derived `Idempotency-Key`, extracts `receipt_pointer = "/id"`, and reports `dispatched_unverified` because the response passed route validation):

```json
{"exit_code":0,"ok":true,"status":"dispatched_unverified","next":"done","data":{"acceptance_id":null,"attempt_ref":"att-...","disposition":"dispatched_unverified","receipt":"pi_...","revision":0,"work_key":"stripe:acct-example:test:payment:order-42:g1"}}
```

Running the exact same command again replays the stored result without sending a second HTTP write (`"replayed":true`):

```json
{"exit_code":0,"ok":true,"status":"dispatched_unverified","next":"done","replayed":true,"data":{"acceptance_id":null,"attempt_ref":"att-...","disposition":"dispatched_unverified","receipt":"pi_...","revision":0,"work_key":"stripe:acct-example:test:payment:order-42:g1"}}
```

Re-sending the same `--work-key` with different parameters (such as a different `amount`) is refused with exit `3`, `status: "work_binding_conflict"`, and `next: "fix_input"`, sending nothing. Restore the original parameters if retrying the same operation; mint a new key only for a separately authorized business operation. To run offline crash, formal-proof, and fault-simulation checks locally with no API account, see [Local verification and crash tests](#local-verification-and-crash-tests).

## Calls and work keys

- The trusted **tool harness** atomically persists one durable operation ID, target authority, route, and approved parameters **before first submission**, then passes that ID as `--work-key` (authority-wide, not scoped per UID, route, process, or agent): e.g. `stripe:acct-example:test:payment:order-42:g1` or `gh:repo-123:issue:ticket-481`.
- Reuse the exact same authority, route, `work_key`, and parameters across timeouts, restarts, retries, and replacement workers. Do not derive identity from LLM output, tool-call IDs, worker IDs, timestamps, or payload hashes.
- **Lost original identity? Stop.** Do not submit anything or invent a replacement key. Harness enforcement holds only if agents cannot bypass it via direct `agent.sock` or provider access.
- Mutations require `--work-key` (1–256 UTF-8 bytes containing non-whitespace characters); reads do not accept `--work-key`. Never mint a new key after exit `4`, and never embed secrets in keys.
- Pass one JSON object containing the declared path, query, and body parameters via `--json` or `--stdin`. `--wait SECS` defaults to `30` (`0..=120`); for newly admitted mutations, `--wait 0` (or wait expiry) returns exit `2`, `status: "in_flight"`, `next: "inspect"`. Re-calling an `in_flight` key attaches to the existing attempt without sending again.
- `--root DIR` (before or after the subcommand) overrides `BSPENT_ROOT`; omitting both exits `1` with JSON. Use `bspent capabilities` for live route schemas, `bspent preview <route>` for offline request projection, and `bspent <command> --help` for flags.

## Exit status and next

Operational commands (including exit-`1` argument and config errors) write one compact JSON object to stdout. `--help`, `--version`, and `service` templates write plain text; `bspent run` writes `bspent event=...` lifecycle lines to stderr.

Exit codes:

- `0` — command completed or a stored result was replayed.
- `1` — local configuration, argument, root custody, or input error (nothing submitted).
- `2` — pending or deferred; follow `next`.
- `3` — refused; inspect `status` and `error`.
- `4` — uncertain or disputed; execution may have occurred (do not resend the write).

Agent decision loop (follow the closed `next` field):

- `done` — return the recorded result; no further action.
- `inspect` — inspect the original key (`bspent inspect -- "$key"` as the originating caller UID, or `bspent inspect --admin -- "$key"` / `bspent health` over `admin.sock`); do not resubmit merely because the caller timed out.
- `retry_same_request` — wait `retry_after` seconds if present, apply bounded backoff, and retry with the exact same authority, route, `work_key`, and parameters (`bspent` never sleeps or auto-retries for you).
- `fix_input` — fix invalid arguments or restore the approved request; never escape a binding conflict by changing keys.
- `operator_required` — halt automation and escalate to an operator.

Framework retries and MCP cancellation (`notifications/cancelled`) are not evidence of non-execution.

Notes on interpreting responses:

- `retry_after`, when present, is a delay in seconds; it does not authorize retrying operator-gated states. `unbound`, `paused`, `binding_unverified`, `max_unresolved_attempts_reached`, `max_work_keys_reached`, `insufficient_free_disk_reserve`, and `circuit_breaker_open` on a mutation-only target return `next: "operator_required"` without `retry_after` (transient limits such as `sender_limit`, `connection_limit`, and cooldowns on targets with safe read probes return `retry_same_request` with `retry_after`).
- `dispatched_unverified` means the HTTP response passed route validation; `accepted` requires a positive lookup or operator attestation; neither proves downstream business settlement; `replayed: true` means no new HTTP write was sent.
- IPC replies are bounded (`1.5 MiB`). Check `data.receipt_omitted`, `data.fields_omitted`, and `data.data_omitted` before assuming returned evidence is complete.

## Health

`bspent health` queries `admin.sock`. Normal replies exit `0` even when unhealthy (daemon down exits `2` `daemon_unavailable`; storage errors exit `4`). Inspect `status` (`ok`, `waiting`, or `needs_operator`) and `directive` (example uses `jq`):

```sh
bspent health | jq -e '.status == "ok" and .data.capacity.work_keys_remaining > 0'
```

`data` also reports `active_agent_connections`, `active_admin_connections`, `active_senders`, and `capacity` limits (`max_connections`, `max_admin_connections`, `unresolved_headroom`, `work_keys_remaining`, `free_disk_bytes`, `disk_reserve_ok`). The health query itself occupies one admin connection. `bspent run` stderr events are operational diagnostics, not a substitute for `health` or durable evidence.

## Recovery

If a mutation returns exit `4` or its reply is lost, keep the original `work_key`. Do not change keys, routes, or providers to bypass the recorded attempt.

As the operator, inspect the target (using the affected `work_key` as `$key`):

```sh
key="stripe:acct-example:test:payment:order-42:g1"
bspent health
bspent list --admin --unresolved --limit 200
bspent inspect --admin -- "$key"
```

`list --admin --unresolved` queries `admin.sock` and returns `unknown` and `disputed` works newest first (at most `200` per call, no cursor; narrow with `--route` or `--since <unix_seconds>`, or inspect known keys directly). Branch on `data.work.disposition`:

- **`dispatched_unverified` or `accepted`:** already settled; stop.
- **`in_flight`:** attempt is still active; wait and inspect again.
- **`eligible` (latest attempt `aborted_local`):** no wire bytes were sent; retry the original `bspent call` reusing the same `work_key` and payload. Do **not** run `--not-executed` on an `aborted_local` attempt (that creates a permanent `disputed` contradiction).
- **`blocked_capacity` or `local_abort_limit`:** ordinary admission is refused; inspect `bspent health` and resolve capacity or local failures before retrying.
- **`disputed`:** permanent contradiction; stop and reconcile externally.
- **`unknown`:** take the affected `attempt_ref` from `data.work.attempts[]` as `$ref` and record a short operator `$reason`:
  - **Positive lookup configured:** check `lookup_remaining`, run `bspent resolve "$ref" --lookup`, then re-run `bspent inspect --admin -- "$key"`. The frozen historical route contract persisted in `attempts.route_snapshot_json` must authorize lookup (neither bundled example does); a positive match requires a 2xx GET with exact `attempt_ref` correlation, valid acceptance ID, and a non-null receipt when `lookup.receipt_pointer` is set. A 404, missing correlation, unreachable provider, or exhausted `lookup_remaining` never establishes non-execution.
  - **Execution confirmed externally:** `bspent resolve "$ref" --accepted --reason "$reason" --confirm` (add `--acceptance-id ID` when available).
  - **Non-execution independently confirmed:** `bspent resolve "$ref" --not-executed --reason "$reason" --confirm`. An HTTP error, inconclusive lookup, or eventually consistent search API (such as Stripe Search) does not establish non-execution.

After confirmed non-execution, inspect the work again. Only when its disposition is `replacement_required` may an operator authorize and immediately dispatch a new revision (`revision + 1`, with a new derived `Idempotency-Key` if `idempotency_key_header` is configured) by passing the complete parameter JSON object in `replacement.json`:

```sh
bspent resolve "$ref" --replace --stdin --confirm < replacement.json
```

For storage faults, missing witnesses, or backup restoration, see [Authority recovery](SECURITY.md#authority-recovery). Do not run `init` again on an active authority (to tear down a throwaway test directory, stop the daemon and remove both `$BSPENT_ROOT` and its matching witness/lock files under `~/.bspent-targets/`).

## Target configuration

Bundled examples: [examples/stripe.toml](examples/stripe.toml) (optionally pin a tested `Stripe-Version` under `[target.headers]`) and [examples/github.toml](examples/github.toml) (replace `OWNER/REPO`, trim unused routes, and store the raw GitHub token without `Bearer `). Both are validated locally against schema and fixture contracts; local validation does not guarantee live third-party API compatibility.

- **Routes:** `GET`/`HEAD` reads (`body_encoding` defaults to `none`) and `POST`/`PUT`/`PATCH`/`DELETE` mutations (`body_encoding` defaults to `json`, also supports `form_urlencoded` and `none`). `path_params` supports `positive_integer`, `safe_segment`, and `workflow_filename`; `query_params` supports `positive_integer`, `safe_segment`, `boolean`, and `enum`.
- **Authentication:** `credential_file` or `systemd_credential` under `[target.auth]`, with `scheme` set to `header` (default, adds `Authorization: Bearer `), `basic` (for Stripe, store `sk_test_...:` with a trailing colon), or opt-in `query_param` (requires both `allow_query_secret = true` and `query_param_name`). `rotation_mode` defaults to `pause` (opt-in `verify_on_change` supports externally refreshed OAuth 2.0 Bearer tokens for the same pinned principal).
- **Mapping a new REST API:**
  - Set `target.origin` to the canonical HTTPS origin only (`https://host[:port]`; ambiguous numeric IPv4 spellings are rejected offline and before DNS); put endpoint paths on individual routes.
  - Configure `[target.auth]` (for a raw API-key header, set `header` and `prefix = ""`; keep secrets out of TOML) and pair `identity_path` with `identity_pointer` when a safe identity GET exists.
  - Declare URL placeholders in `path_params`, caller query fields in `query_params`, and fixed query params in `static_query`.
  - Declare allowed body keys in `body_allowed` (`body_required` is a subset of `body_allowed`) and reserve fixed fields in `static_body` (disjoint from caller-controlled fields).
  - Choose `body_encoding`: `json` allows nested values under allowed keys; `form_urlencoded` accepts strings, numbers, and booleans only; `none` forbids body fields.
  - Declare `success_statuses`, `response`, optional `assert_json`, `receipt_pointer`, and `idempotency_key_header` (only when supported upstream). Add an `example`, run `bspent check`, and inspect projected requests offline with `bspent preview <route> --json '{...}'` (reads `target.toml` only, never loads credentials; only credential-derived values become placeholders while static headers, prefixes, parameters, and bodies print verbatim, and transport framing and admission are excluded).
- **Service templates:** `bspent service --systemd` (hardened two-UID system unit), `bspent service --systemd-user` (single-UID user unit, duplicate-write fence only; use `loginctl enable-linger` if persistence past logout is needed), and `bspent service --launchd` require an existing root and print templates to stdout without installing or starting them. Systemd units use `Type=notify` (requires systemd `>= 242`) to signal socket readiness; check `bspent health` (`status == "ok"` and remaining capacity) and handle admission-time responses for write availability.

See [SECURITY.md](SECURITY.md) for trust boundaries, two-UID isolation, service prerequisites, backup/recovery, and verification.

## Architecture and Blood capability isolation

- `core/` (`bspent.core`, `caps: []`, zero FFI): Pure write-fence state machine, compile-time `linear struct WriteTicket -> DispatchedLease`, `AuthorityKernel`, SSRF `ip_guard`, authority-salted circuit breaker and monotonic-floor rate-limit policy, strict duplicate-key-rejecting JSON parser, HTTP/1.1 request validator/encoder, and secret redaction.
- `config/` (`bspent.config`, `caps: []`, zero FFI): `target.toml` `schema = 1` parser (`deny_unknown_fields`, strict field types, ambiguous numeric IPv4 rejection, complete header collision matrix), request/preview projection, frozen historical lookup contract codec, brand-neutral `wf-idem-v1` idempotency derivation, and positive-only lookup validation.
- `runtime/` (`bspent.runtime`, explicit 9-symbol POSIX FFI allowlist, zero `std.Unsafe`): OS hardening (`umask(0077)`, `RLIMIT_CORE=0`, `PR_SET_DUMPABLE=0`), `linear struct std.crypto.Secret<Vec<u8>>` credential custody with descriptor-pinned `std.sys.Fs.read_regular_bounded_fd` and volatile `Bytes.zeroize`, atomic external witness (`std.os.sync` / macOS `F_FULLFSYNC`), pure-Blood `pkg/bsqlite` WAL ledger with pre-compiled `linear struct StmtBank` and hard-linked sidecar rejection, guarded HTTP/1.1 over `pkg/tls/io` + `pkg/http` (strictly single-shot `Connection: close` for all mutations, probes, lookups, and non-`safe_read` reads; bounded `<= 2` keep-alive `linear struct SafeReadPool` for explicit `safe_read` routes with zero automatic retries and epoch-scoped invalidation), `WFV2`/`WFQ2` Unix IPC, and a single-reactor `std.sys.Poll`/`TimerHeap`/`Signals` daemon with 1 Authority Owner and 5 fixed outbound lanes.
- `cli/` (`bspent.cli`): 13-command CLI entry point (`init`, `check`, `preview`, `run`, `service`, `capabilities`, `call`, `inspect`, `list`, `health`, `pause`, `resume`, `resolve`).

## Local verification and crash tests

From a source checkout, run the full offline workspace verification suite (requires no API credentials or external network access):

```sh
blood check
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

Targeted suites include:

- **Formal proofs (`pkg/verify`):** `BLOOD_NO_VERDICT_CACHE=1 blood test -k "write_fence_spec"` — exhaustive BFS safety, two-artifact persistence-phase BFS proof, Tarjan LTL liveness, output-aware `refine_out` conformance, symmetry-folded multi-work proof, linearizability, 6 exhaustive `verify.Model` concurrency proofs, and 26 exact-identity fail-first mutation gates (8 core/breaker + 1 linearizability + 8 persistence-phase + 9 concurrency).
- **Real TLS 1.3 & SQLite boundary tests:** `BLOOD_NO_VERDICT_CACHE=1 blood test -k "boundary:"` — offline real TLS 1.3 `close_notify` vs raw TCP EOF truncation, partial ciphertext EOF, real `SafeReadPool` eviction & `peer_closed()` rejection, differential send-backpressured `POLLIN | POLLOUT` readiness, `Retry-After` HTTP-date ceiling rounding, isolated `StoreRefusal` vs `ENOSPC` storage-fault recovery, and strict `idx_works_updated` tied-timestamp ordering.
- **Deterministic disk-crash chaos (`std.sim.SimHost`):** `BLOOD_NO_VERDICT_CACHE=1 blood test -k "SimHost"` — real `pkg/bsqlite` WAL ledger under simulated power-loss crashes, `EIO`, `ENOSPC`, subsector tears, orphan recovery, and backward wall-clock jumps.
- **Seeded blind wire-only fault simulation:** `BLOOD_NO_VERDICT_CACHE=1 blood test -k "stateful_sim"` — 12 seeded runs × 24 fault steps against a wire-only mock upstream covering `json`, `form_urlencoded`, and `none`/204 encodings, witness faults, mid-run restarts, concurrent lookup races, `429 Retry-After` persistence, historical lookup persistence, and shutdown draining.
- **Zero-allocation proof, fuzzing & sanitizers:** `@budget(max_heap_allocs: 0)` on 10 core hot-path ops, `blood test -k "fuzz:" --seeds 0:250`, `blood test --guard=underflow`, and `blood test -k "transport: vectored" --tsan`.

## License

MIT. See [LICENSE](LICENSE).
