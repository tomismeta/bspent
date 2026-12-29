# bspent

[![Release](https://img.shields.io/github/v/release/tomismeta/bspent?label=release&color=7f1d1d)](https://github.com/tomismeta/bspent/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/tomismeta/bspent/ci.yml?branch=main&label=CI&color=2563eb)](https://github.com/tomismeta/bspent/actions/workflows/ci.yml)
[![Blood: 0.0.26](https://img.shields.io/badge/Blood-0.0.26-dc1f3a)](./workspace.blood)
[![License: MIT](https://img.shields.io/badge/license-MIT-6f42c1)](./LICENSE)

> Experimental pure-[Blood](https://github.com/anomalyco/blood) (`0.0.26`) rewrite of [spent](https://github.com/tomismeta/spent) — use [spent](https://github.com/tomismeta/spent) for production workloads.

**At-most-once API writes for agents**, implemented in pure native **Blood (`0.0.26`)** with zero custom C code and zero `std.Unsafe`. Supply a durable `work_key` and reuse it on retry: within one surviving local authority, `bspent` dispatches **at most one HTTP write per authorized `(work_key, revision)`**, even without upstream idempotency support. Optionally bound flat or nested JSON fields, validate work keys, enforce finite allowances, settle validated business refusals, require operator approval, or close non-executed work. If the outcome is uncertain, **the attempt is spent**.

- **Retry without repeating a write:** Before dispatching a mutation, `bspent` commits the admission to pure-Blood `pkg/bsqlite` and updates a separate witness file (`std.os.sync` / macOS `F_FULLFSYNC`), minting a compile-time `linear struct AuthorizedDispatch -> WriteTicket -> DispatchedLease`. Settled successes (`http_success_validated`, `execution_confirmed`) and validated business refusals (`http_refusal_validated`) replay locally, reusing a bound `work_key` with different parameters is refused, and optional `work_key_template` rules validate caller-supplied keys against required request fields (`bspent` never generates keys).
- **Stop on uncertainty:** If execution cannot be established after a possible dispatch — such as a mid-send crash, dropped connection, or truncated response — the attempt remains `outcome_unknown` across restarts. Re-dispatch stays blocked until non-execution is confirmed and an operator authorizes a replacement revision or closes the work (`not_executed_closed`).
- **Grant configured authority, not credentials:** Agents call only declared routes on one pinned HTTPS origin with optional strict scalar bounds (`min_int`, `max_int`, `max_bytes`, `enum`) over flat fields or closed nested JSON objects (RFC 6901 pointers), rate limits, and circuit breakers. Multi-account custody (three-account `0711`/`0710` or two-UID `0710`) isolates credentials, SQLite state, and `admin.sock` from agents; single-UID mode is for local testing and can be bypassed by a same-UID process.
- **Limit admissions, require approval, and settle cleanly:** Optional `[allowance]` limits cap admitted writes, the sum of an integer field (body-field or implicit unit mode), or both — debited at admission and never refunded or auto-renewed. Optional multi-account `approval` holds the frozen request for operator review; callers may permanently withdraw a pending approval (`bspent withdraw`), operators may permanently deny (`bspent deny`) or directly dispatch (`bspent approve --confirm [--wait SECS]`), and permanent tombstones/closeouts are sealed into the external witness chain.
- **Script the next step:** Operational commands write one compact `contract_version: 1` JSON object (`{contract_version, exit_code, next, error?, retry_after?, data?}`), exit `0`–`4`, and return a closed `next` action (`done`, `inspect`, `retry_same_request`, `fix_input`, or `operator_required`). `bspent` never automatically retries an HTTP write.

*Scope:* One self-contained native binary (Linux/macOS, linking only OS `libc`/`libm` or `libSystem`) with pure-Blood `pkg/bsqlite` storage, Unix domain sockets, and no listening TCP ports. One local authority is a target directory plus a separate witness file on one host; the guarantee covers physical HTTP dispatch, not exactly-once execution or upstream deduplication. Outbound requests use direct HTTPS by default via Blood `0.0.26`'s `pkg/tls` and `pkg/tls/io` (classical TLS 1.3 `X25519`/`P-256` verified against host system roots via `tls.TrustStore.system()`; no hybrid post-quantum key exchange yet; ambient proxies ignored). Blood `0.0.26`'s `pkg/tls`, `pkg/tls/io`, `std.crypto`, and `pkg/bsqlite` are pre-alpha and unaudited — see [SECURITY.md](SECURITY.md) for the full trust model and limitations.

## Quick start

Download a prebuilt release archive (`aarch64-apple-darwin`, `x86_64-unknown-linux-gnu`, or `aarch64-unknown-linux-gnu`) from [GitHub Releases](https://github.com/tomismeta/bspent/releases/latest) — no Blood toolchain, `libsqlite3`, or `libssl` required:

```sh
TARGET="aarch64-apple-darwin"
curl -fsSLO "https://github.com/tomismeta/bspent/releases/download/v0.0.4/bspent-v0.0.4-${TARGET}.tar.gz"
curl -fsSLO "https://github.com/tomismeta/bspent/releases/download/v0.0.4/bspent-v0.0.4-${TARGET}.tar.gz.sha256"
shasum -a 256 -c "bspent-v0.0.4-${TARGET}.tar.gz.sha256"
tar -xzf "bspent-v0.0.4-${TARGET}.tar.gz"
```

On Linux or macOS, you can also verify against the combined `SHA256SUMS` (`grep "bspent-v0.0.4-${TARGET}.tar.gz" SHA256SUMS | sha256sum -c -`, or `shasum -a 256 -c -` on macOS). Place `bspent` on your `PATH` (archives also bundle `examples/`), or build from a local checkout with Blood `0.0.26` (`blood build bspent.cli.main --opt z --lto full -o ./bspent`). Upgrading from `v0.0.3`? State, witness, IPC, and JSON envelope formats are clean-break and not migrated; see [Upgrading from v0.0.3](#upgrading-from-v003).

### 1. Operator setup (Stripe test mode)

Use [examples/stripe.toml](examples/stripe.toml) without edits. Single-UID mode below is for local testing; see [SECURITY.md](SECURITY.md#accounts-permissions-and-sockets) for three-account (`0711`/`0710`) and two-UID (`0710`) credential isolation and operator approval setup:

```sh
export BSPENT_ROOT="$HOME/bspent-stripe-test"
mkdir -m 0700 "$BSPENT_ROOT"
install -m 0600 examples/stripe.toml "$BSPENT_ROOT/target.toml"
```

Store a Stripe **test-mode** secret key (`sk_test_...`) with a trailing colon for HTTP Basic auth (keep separate target roots for test and live modes — `/v1/account` binds the account ID, not the mode):

```sh
(umask 077 && read -rs K && printf '%s:' "$K" > "$BSPENT_ROOT/credential" && unset K)
chmod 0400 "$BSPENT_ROOT/credential"
```

Review `$BSPENT_ROOT/target.toml` and trim unused routes. Preview a request offline (validates `body_bounds`, nested object schemas, and `work_key_template`, and reports the proposed allowance debit without opening credentials, SQLite, or the network), check config and custody (including static-header credential warnings), initialize once, and run the daemon:

```sh
bspent preview create_payment_intent \
  --work-key "stripe:acct-example:test:payment:order-42" \
  --json '{"amount":2500,"currency":"usd","metadata[order_id]":"order-42"}'
bspent check && bspent init
bspent run
```

`check` validates config, credential readability, socket-path length (`<= 100` bytes), custody, and static-header credential hazards offline; `init` creates `$BSPENT_ROOT/effects.sqlite3` and a separate witness file under `~/.bspent-targets/` in `unbound` state (run `init` only once). In a second terminal, verify the remote account binding and open admission:

```sh
export BSPENT_ROOT="$HOME/bspent-stripe-test"
bspent resume
```

### 2. Agent API calls

Export `BSPENT_ROOT` (or pass `--root DIR`), inspect declared routes, bounds, allowance limits, and exit-code categories, then issue a read and a mutation:

```sh
bspent capabilities
bspent call list_payment_intents --json '{"limit":5}'
bspent call create_payment_intent \
  --work-key "stripe:acct-example:test:payment:order-42" \
  --json '{"amount":2500,"currency":"usd","metadata[order_id]":"order-42"}'
```

First mutation call sends one HTTP `POST` with a derived `Idempotency-Key`, debits `1` admission and `2500` USD cents, and extracts `receipt_pointer = "/id"`. Repeating the exact command returns the stored result locally with `"replayed":true`, without another write or allowance debit. Changing parameters under a bound `--work-key` returns exit `3` (`work_binding_conflict`, `next: "fix_input"`) before current route bounds are evaluated; out-of-bounds inputs on an unbound key return exit `1` before admission. To exercise crash recovery and formal proofs offline with no API account, see [Local verification and crash test](#local-verification-and-crash-test).

## JSON envelopes and outcomes

Operational commands (including argument, cursor, and validation errors) write one compact `contract_version: 1` JSON object to stdout (`--help`, `--version`, and `service` templates write plain text; `bspent run` writes lifecycle events and startup errors to stderr). Top-level keys are strictly a subset of `{contract_version, exit_code, next, error, retry_after, data}`, with `error` always `{code, message}` when present.

### Literal response examples

First mutation call (exit `0`, `replayed: false`) vs identical replay or attached settlement (exit `0`, `replayed: true`):

```json
{"contract_version":1,"exit_code":0,"next":"done","data":{"attempt_ref":"att-...","disposition":"http_success_validated","execution_id":null,"execution_source":null,"receipt":"pi_123","replayed":false,"revision":0,"work_key":"wk-1"}}
{"contract_version":1,"exit_code":0,"next":"done","data":{"attempt_ref":"att-...","disposition":"http_success_validated","execution_id":null,"execution_source":null,"receipt":"pi_123","replayed":true,"revision":0,"work_key":"wk-1"}}
```

Triggered approval (exit `2`, frozen without dispatch or allowance debit) and validated `402` business refusal (exit `3`, `next: "done"`, `replayed: false` first / `true` on replay):

```json
{"contract_version":1,"exit_code":2,"next":"inspect","error":{"code":"approval_pending","message":"Request requires operator approval (apr-...)."},"data":{"approval_ref":"apr-...","expires_at_unix":1798490523,"route":"pay","work_key":"wk-2"}}
{"contract_version":1,"exit_code":3,"next":"done","error":{"code":"upstream_refused","message":"attempt att-... refused by upstream"},"data":{"attempt_ref":"att-...","disposition":"http_refusal_validated","http_status":402,"replayed":false,"revision":0,"work_key":"wk-402"}}
```

Uncertain outcome (exit `4` — **do not retry or change keys**), permanently closed work (exit `3`, `next: "done"`), and safe read (exit `0`):

```json
{"contract_version":1,"exit_code":4,"next":"operator_required","error":{"code":"outcome_unknown","message":"attempt att-... settled as outcome_unknown; inspect the original work for evidence Execution may have occurred. Do not resend the write, change keys, or switch routes/providers."},"data":{"attempt_ref":"att-...","disposition":"outcome_unknown","replayed":false,"revision":0,"work_key":"wk-500"}}
{"contract_version":1,"exit_code":3,"next":"done","error":{"code":"work_closed","message":"work_key 'wk-500' is permanently closed"},"data":{"attempt_ref":"att-...","disposition":"not_executed_closed","revision":0,"work_key":"wk-500"}}
{"contract_version":1,"exit_code":0,"next":"done","data":{"body":{"data":[{"id":"pi_1"}]},"http_status":200}}
```

`bspent inspect wk-500` (agent view, omits private operator notes and raw evidence) vs `bspent inspect --admin wk-500` (operator view, includes `attempts[]` provenance, `evidence[].metadata.http_status`, `has_more_evidence`, and optional `next_cursor`):

```json
{"contract_version":1,"exit_code":0,"next":"operator_required","data":{"approval":null,"request_activity":{"...":"..."},"work":{"attempts":[{"attempt_ref":"att-...","created_at_unix":1798489623,"lookup_count":0,"revision":0,"state":"outcome_unknown","updated_at_unix":1798489623}],"disposition":"outcome_unknown","next":"operator_required","revision":0,"route":"pay","work_key":"wk-500"},"work_key":"wk-500"}}
{"contract_version":1,"exit_code":0,"next":"operator_required","data":{"approval":null,"request_activity":{"...":"..."},"work":{"attempts":[{"admission_seq":3,"attempt_ref":"att-...","created_at_unix":1798489623,"lookup_count":0,"revision":0,"state":"outcome_unknown","sum_debit":0,"updated_at_unix":1798489623}],"caller_uid":501,"disposition":"outcome_unknown","evidence":[{"attempt_ref":"att-...","id":3,"kind":"uncertain","metadata":{"http_status":500},"observed_at_unix":1798489623,"provenance":"upstream_uncertain","reason":"unexpected HTTP status 500","source":"upstream_http"}],"has_more_evidence":false,"next":"operator_required","revision":0,"route":"pay","work_key":"wk-500"},"work_key":"wk-500"}}
```

### Exit codes and closed `next` actions

- `0` — completed or replayed (`call` success, `read`, `withdraw` including repeated identical withdraw, `deny`, `approve` settled success, `resolve --executed`/`--not-executed`/`--close`, `inspect`, `list`, `health`, `capabilities`, `init`, `pause`, `resume`, `check`).
- `1` — local configuration, argument, cursor (`invalid_cursor`), custody, bound, or template error; no HTTP write admitted.
- `2` — pending or deferred (`approval_pending`, `in_flight`, `aborted_local`, `unbound`, `paused`, `daemon_unavailable`, `connection_limit`, `min_spacing`, `traffic_restricted`, `circuit_breaker_open`, or durable capacity blocks); follow `next`.
- `3` — refused (`upstream_refused`, `work_closed`, `not_found`, `approval_denied`, `approval_withdrawn`, `withdraw_refused`, `work_binding_conflict`, exhausted allowances, denied/expired/invalidated/consumed approvals, `replacement_required`/`blocked_capacity`/`local_abort_limit`, `clock_discontinuity`, `permission_denied`, `invalid_authority_path`, `protocol_mismatch`, `unauthorized`).
- `4` — uncertain, disputed, or local storage/continuity fault (`outcome_unknown`, `disputed`, `uncertain_after_submission`, `admin_reply_lost`, `storage_fault`, `continuity_failed`); execution may have occurred.

Always branch on the closed `next` field (not on whether `retry_after` is present):

- `done` — terminal outcome (`http_success_validated`, `execution_confirmed`, `http_refusal_validated`, `not_executed_closed`, `approval_denied`, `approval_withdrawn`, or completed operator action); stop.
- `inspect` — inspect the original key (`bspent inspect -- "$key"` or operator `--admin` / `--approval-ref` / `health`); do not resubmit on `in_flight`, `approval_pending`, `aborted_local`, or lost replies.
- `retry_same_request` — wait `retry_after` seconds when present (bounded backoff) and retry with the exact same authority, caller UID, route, `work_key`, and parameters.
- `fix_input` — fix invalid flags, cursors, bounds, or template mismatches; on `work_binding_conflict`, resend the original parameters rather than changing keys.
- `operator_required` — halt automation and escalate to an operator.

### Upstream HTTP outcomes and terminal semantics

`bspent` separates **validated HTTP success** (`http_success_validated`: upstream returned a declared success status and passed `assert_json` / `receipt_pointer` / secret-echo checks) from **independently confirmed execution** (`execution_confirmed`: established by a positive HTTP `200` correlation lookup or explicit operator `--executed` attestation).

- **Declared success status + valid body/receipt:** settles as `http_success_validated` (exit `0`, `next: "done"`). Replays locally without a second write.
- **Declared success status + invalid JSON, duplicate keys, missing receipt/assertion, unsupported `Content-Encoding`, or echoed credential:** settles as `outcome_unknown` (exit `4`, `next: "operator_required"`). The HTTP write already reached the server.
- **Opt-in `[routes.<name>.refusal]` (`402` only) + complete strict JSON matching every `assert_json` predicate:** settles permanently as `http_refusal_validated` (exit `3`, `error.code: "upstream_refused"`, `next: "done"`). Allowance debit is permanent; `--replace` is refused; identical retries replay locally without a second write.
- **Partial `402`, unmatched `402`, unexpected `4xx`/`5xx`, `307`/`308` redirect, `429`, or mid-body TCP reset/timeout:** settles as `outcome_unknown` (exit `4`). `bspent` never auto-retries a mutation and never refunds allowance.
- **Pre-dispatch local failure (before any mutation HTTP bytes leave the host):** settles as `aborted_local` (exit `2`, `next: "inspect"`). Allowance is still debited permanently; the caller may retry with the same `work_key` until `max_local_aborts_per_revision`, or an operator may seal the work closed with `resolve --close`.

## Harness integration guide

Build a thin deterministic wrapper in the **tool harness** (not inside the LLM prompt loop):

1. **Persist intent atomically before first call:** Commit `(authority_root, route, work_key, canonical_params)` in your own durable store *before* invoking `bspent call`. Use a unique authority-wide `work_key` (1–256 non-blank UTF-8 bytes); never derive it from LLM output, tool-call IDs, worker IDs, timestamps, or payload hashes. If original identity is lost, **stop**.
2. **Pass payloads on `--stdin`:** Pipe JSON via `bspent call <route> --work-key "$key" --stdin --wait 30` so parameters never leak into process argv or hit command-line length limits.
3. **Switch strictly on `.next` and persist `approval_ref`:**
   - On `done`: record terminal outcome (`disposition` or `error.code`).
   - On `approval_pending` (`next: "inspect"`): persist `data.approval_ref` alongside your durable intent. Poll `bspent inspect -- "$key"`, or permanently cancel the pending review with `bspent withdraw "$key" --approval-ref "$apr"`.
   - On `in_flight` or lost reply (`exit 4`, `uncertain_after_submission`, `admin_reply_lost`): never mint a new key; re-run `bspent inspect -- "$key"` or re-issue the exact same `call` to attach/replay.
   - On `retry_same_request`: sleep `retry_after` seconds (if present) and retry the identical command.
   - On `operator_required` or `fix_input`: stop retrying and surface the envelope.
4. **Scan all revisions on `inspect`:** When checking work history, inspect `data.work.disposition` first and scan `data.work.attempts[]` across all `revision` values (do not hardcode `attempts[0]`). Remember `data.approval` may carry historical `expired`/`invalidated` rows alongside active `data.work`; always trust top-level `.next`.
5. **Drain cursor-paginated lists completely:** All `bspent list` modes return `data: { items, next_cursor, has_more }`. Loop passing `--cursor "$cur"` with identical filters and scope until `has_more` is `false`. For deep evidence histories on `bspent inspect --admin`, page with `data.work.has_more_evidence` and `data.work.next_cursor`. Check `data.{receipt,fields,items,data}_omitted` before assuming an IPC reply (capped at `1.5 MiB`) is complete.
6. **Keep reconciliation external:** `bspent` guarantees at-most-once dispatch per `(work_key, revision)` within one local authority; your harness owns durable intent outboxes, cross-host coordination, and business-level reconciliation.

## Optional admission controls and target recipes

Enable each control independently in `target.toml` (strict unknown-field rejection; zero enable flags):

```toml
[target]
origin = "https://api.example.test"
identity_path = "/v1/me"
identity_pointer = "/account/id"

[target.auth]
scheme = "header"
header = "X-Api-Key"
prefix = ""
credential_file = "credential"
rotation_mode = "verify_on_change"

[allowance.admissions]
limit = 100

[allowance.sum]
field = "/payment/amount"
implicit_unit = "usd_cents"
limit = 50000

[routes.create_order]
kind = "mutation"
method = "POST"
path = "/v1/orders/{flight-orderId}"
path_params = { "flight-orderId" = "safe_segment" }
body_allowed = ["payment"]
body_required = ["payment"]
work_key_template = "ord:{flight-orderId}:{/payment/order_id}"
success_statuses = [201]
response = "json"
receipt_pointer = "/id"

[routes.create_order.body_bounds]
"/payment/amount" = { min_int = 1, max_int = 10000 }
"/payment/order_id" = { max_bytes = 64 }

[routes.create_order.refusal]
statuses = [402]
assert_json = { "/error/type" = "card_error", "/error/amount_received" = 0 }

[routes.create_order.lookup]
path = "/v1/orders/by-attempt/{attempt_ref}"
correlation_header = "X-Attempt-Ref"
match_attempt_ref_pointer = "/attempt_ref"
execution_id_pointer = "/id"
receipt_pointer = "/id"
max_lookups = 3

[routes.list_orders]
kind = "read"
safe_read = true
method = "GET"
path = "/v1/orders"
query_params = { "created[gte]" = "positive_integer", "page.size" = "positive_integer", "expand[]" = "safe_segment" }
success_statuses = [200]
response = "json"
```

- **Positive lookup (`[routes.<name>.lookup]`):** Declare a read-only correlation lookup when your upstream persists `correlation_header` (`{attempt_ref}`) and supports strongly consistent point lookups; [examples/stripe.toml](examples/stripe.toml) and [examples/github.toml](examples/github.toml) omit `lookup` because third-party SaaS APIs rarely expose strongly consistent point lookups by custom attempt headers, while the [Local verification and crash test](#local-verification-and-crash-test) below exercises full offline `resolve --lookup` recovery.

- **Closed nested JSON selectors (`body_bounds`, `[allowance.sum]`, `[approval].above`):** Declare top-level field names or RFC 6901 pointers (e.g. `"/payment/amount"`, JSON body encoding only) with `min_int`/`max_int` (exact signed 64-bit integers; floats/strings rejected), `max_bytes`, or typed `enum`. Declaring nested pointers closes every parent object branch (undeclared sibling keys are rejected with exit `1`). Array indexes, wildcards, and static/caller deep merges are forbidden.
- **Structured query/form keys and path params:** Query and form parameter names support flat, bracketed (`created[gte]`), dotted (`page.size`), and trailing-array literal (`expand[]`) forms while rejecting scalar/container and dot/underscore alias collisions. Path placeholders allow ASCII letters, digits, `_`, and `-` (`{flight-orderId}`).
- **GraphQL `static_body` caveat:** Pin fixed `query` / `operationName` fields in `static_body` and keep caller parameters as bounded top-level or closed nested JSON fields; `static_body` never deep-merges into caller-owned nested objects.
- **`work_key_template`:** Validates — never generates — `--work-key` against required path, query, or explicitly bounded body fields/pointers with ASCII punctuation separators and static `<= 256`-byte length checks.
- **`[allowance]`:** Supports `[allowance.admissions]`, `[allowance.sum]`, or both. `[allowance.sum]` accepts either body-asserted units (`unit_field = "currency"`, `unit_value = "usd"` — every mutation route must require both `field` and `unit_field`) or an operator-asserted implicit unit (`implicit_unit = "usd_cents"` — omits `unit_field`). Allowance debits at admission permanently and never refunds; once `admission_seq > 0`, the sum domain cannot be added, removed, or changed (editing only `limit` and restarting is supported without invalidating pending approvals).
- **`[routes.<name>.approval]` (multi-account custody required):** Require approval on every call (omit `above`) or strictly above a bounded integer threshold (`above = { field = "amount", value = 2500 }`, `ttl_secs = 1..=86400`), with non-zero `target.operator_uid` and three-account (`0711` root, disjoint `0710` `admin/` & `agent/`) or two-UID (`0710` root) custody (see [SECURITY.md](SECURITY.md#approval-separation-tombstones-and-peer-authentication)).
  - Neither controller UID nor `operator_uid` may submit mutations on `agent.sock` once any approval route exists (`exit 3`, `unauthorized`).
  - Callers cancel their own pending approval permanently via `bspent withdraw "$key" --approval-ref apr-...`.
  - Operators inspect, approve (direct dispatch with `--wait 0..=120`), or permanently deny via `admin.sock`:

```sh
bspent list --admin --needs-action --limit 50
bspent list --pending-approvals --limit 50
bspent inspect --approval-ref apr-...
bspent approve apr-... --confirm --wait 30
bspent deny apr-... --reason "exceeds authorized invoice"
```

  - Both `withdraw` and `deny` seal a permanent payload-free tombstone into `work_tombstones` and the witness chain, freeing the approval buffer immediately; that `work_key` can never be dispatched again (`approval_withdrawn` / `approval_denied`, exit `3`, `next: "done"`). Expiry strips the frozen payload and permits a fresh call, never automatic dispatch.

## Operations: health, rotation, reload, and backups

- **Health & operator `jq` recipes:** `bspent health` exits `0` even when unhealthy (daemon down exits `2`; storage read failures can exit `4`). Inspect `data.health` (`ok`, `waiting`, `needs_operator`), `data.actions` (`pending_approvals`, `unresolved_works`, `replacement_required`, `blocked_works`, `in_flight`, `retryable_works`, `authority[]`), `data.capacity`, and `data.credential_rotations_since_start`:

```sh
bspent health | jq -e '.data.health == "ok" and .data.capacity.work_keys_remaining > 0'
bspent list --admin --needs-action --limit 50 | jq '.data.items[] | {kind, work_key, latest_attempt_ref, approval_ref, disposition}'
```

- **Credential rotation (`pause` vs `verify_on_change`):** `rotation_mode` defaults to `"pause"`. Opt-in `"verify_on_change"` requires `identity_path` and `identity_pointer`, verifies the rotated secret binds the same pinned remote principal before activating, serializes triggering callers through the physical traffic clock (`min_spacing_ms`), and emits `bspent event=credential_rotated principal=...` on stderr. Under **both** modes, any credential change strictly invalidates pending approvals (`state: "invalidated"`, `invalidation_reason: "credential_drift"`, surfaced on `inspect`) because rotated credentials may hold different scopes. Replace credential files atomically under a refresher lock:

```sh
flock "$BSPENT_ROOT/.session.lock" sh -c '
  tmp="$BSPENT_ROOT/.credential.tmp.$$"
  (umask 077 && printf "%s\n" "$NEW_TOKEN" > "$tmp")
  chmod 0400 "$tmp"
  python3 -c "import os; fd=os.open(\"$tmp\", os.O_RDONLY); os.fsync(fd); os.close(fd)"
  mv -f "$tmp" "$BSPENT_ROOT/credential"
'
```

- **Config reload & clean shutdown:** `target.toml` is read at startup only (no `SIGHUP` or live reload). Edit `target.toml`, run `bspent check`, then send `SIGTERM` (or `SIGINT`): the single-reactor loop wakes immediately, new admissions stop, in-flight senders drain up to `shutdown_grace_ms`, and the daemon exits `0`.
- **Service templates & static-header checks:** Print units without installing via `bspent --root /srv/bspent/stripe service --systemd`, `--systemd-user` (single-UID only), or `--launchd` (both systemd units use `Type=notify`, systemd `>= 242`). `bspent check` warns when `[target.headers]` or route headers contain credential-shaped names (`Authorization`, `Cookie`, `X-API-Key`, `*-token`, `*-secret`, `*-password`, `*-access-key`) without printing values.
- **Backup warning (consistency != freshness):** Never back up `effects.sqlite3` without its matching witness file — and **never restore an older matching SQLite + witness pair** to an active authority. A matching older pair passes continuity checks while silently erasing knowledge of later writes, allowance debits, tombstones, and closeouts (see [SECURITY.md](SECURITY.md#authority-backup)).

## Recovery

If a mutation returns exit `4` or its reply is lost, keep the original `work_key`. Do not change keys, routes, or providers to bypass the recorded attempt.

As the operator, inspect the queue and affected work:

```sh
key="stripe:acct-example:test:payment:order-42"
bspent health
bspent list --admin --needs-action --limit 50
bspent inspect --admin -- "$key"
```

Check `data.approval` first (`pending`, `denied`, or `withdrawn` may exist while `data.work` is `null`). Otherwise branch on `data.work.disposition`:

- **`http_success_validated`, `execution_confirmed`, `http_refusal_validated`, or `not_executed_closed`:** already terminal; stop.
- **`in_flight`:** attempt is still active; wait and inspect again.
- **`eligible` (latest attempt `aborted_local`):** no mutation HTTP bytes were sent; retry the original `bspent call` reusing the same key and payload (consumes fresh allowance and triggers approval if the current rule applies). Do **not** run `--not-executed` on an `aborted_local` attempt (creates a permanent `disputed` contradiction); to permanently abandon an exclusively `aborted_local` work without retrying, run `bspent resolve "$ref" --close --reason "$reason" --confirm`.
- **`blocked_capacity` or `local_abort_limit`:** ordinary admission is refused; inspect `bspent health`, adjust limits and restart if appropriate, or permanently close an exclusively `aborted_local` / `not_executed` work via `bspent resolve "$ref" --close --reason "$reason" --confirm`.
- **`disputed`:** permanent contradiction; stop and reconcile externally.
- **`outcome_unknown`:** take the affected `attempt_ref` from `data.work.attempts[]` as `$ref` and record a short operator `$reason`:
  - **Positive lookup configured:** check `lookup_remaining`, run `bspent resolve "$ref" --lookup`, then re-run `bspent inspect --admin -- "$key"`. Only an exact HTTP `200` matching correlation confirms execution; `404`, `201`, missing correlation, unreachable provider, or exhausted `lookup_remaining` never establish non-execution.
  - **Execution confirmed externally:** `bspent resolve "$ref" --executed --reason "$reason" --confirm` (add `--execution-id ID` when available).
  - **Non-execution independently confirmed (keep open for replacement):** `bspent resolve "$ref" --not-executed --reason "$reason" --confirm`. An HTTP error, inconclusive lookup, or eventually consistent search API (such as Stripe Search) does not establish non-execution.
  - **Non-execution independently confirmed and permanently closed (no replacement):** `bspent resolve "$ref" --not-executed --close --reason "$reason" --confirm`.

After confirmed non-execution without `--close`, when `disposition` is `replacement_required`, either close the work permanently (`bspent resolve "$ref" --close --reason "$reason" --confirm`) or authorize and dispatch a new revision (`revision + 1`, new derived `Idempotency-Key` if configured) with the complete parameter JSON object. Replacement re-validates bounds, templates, and `[allowance]` (debiting a new admission); on any approval-configured route it requires the configured `operator_uid` distinct from the original caller and dispatches directly without another pending approval:

```sh
bspent resolve "$ref" --replace --stdin --confirm < replacement.json
```

For clock faults, see [Clock and discontinuity safety](SECURITY.md#clock-and-discontinuity-safety). For storage faults or missing witnesses, see [Authority recovery](SECURITY.md#authority-recovery).

## Upgrading from v0.0.3

`v0.0.4` is a clean-break release for storage (`PRAGMA user_version = 3`), witness (`WF-WITNESS-3`), IPC (`WFNT\x04`), CLI flags (`--executed`, `--execution-id`), and JSON output (`contract_version: 1`). Existing `v0.0.3` authorities fail closed without modifying durable state.

1. On the running `v0.0.3` daemon, pause new admissions (`bspent pause --reason upgrade_cutover`), confirm `active_senders == 0`, and reconcile all unresolved works and pending approvals.
2. Stop the `v0.0.3` daemon cleanly (`SIGTERM`) and archive its target directory and witness file (`~/.bspent-targets/*.witness`) as read-only historical records.
3. Update `target.toml` (rename any `acceptance_id_pointer` lookup key to `execution_id_pointer`, verify `[target.limits]` values are within v0.0.4 upper bounds, and optionally add `[routes.*.refusal]`, `implicit_unit`, or nested JSON pointers).
4. Update client/operator scripts to the `contract_version: 1` envelope (`ok`/`status`/`replayed`/`directive` removed; `error: {code, message}`; `data.replayed`; `data.items` across all `list` modes replacing `data.works` and `data.approvals`; `data.actions.authority` blockers on `health`; state renames `dispatched_unverified` → `http_success_validated`, `accepted` → `execution_confirmed` with `execution_source`, `unknown` → `outcome_unknown`, plus `http_refusal_validated` and `not_executed_closed`; `inspect` miss now exits `3` with `error.code = "not_found"` and `next = "fix_input"` instead of exit `0` with `{work: null, approval: null}`; kernel `EACCES` now exits `3` with `permission_denied` and `next = "operator_required"` instead of exit `2` `daemon_unavailable`; mandatory non-blank `--reason` on `deny` and `--confirm` on `approve`/`resolve`; `--executed`/`--execution-id`; `list --admin --needs-action` with `latest_attempt_ref` + `--cursor`).
5. Create a fresh target directory, install the updated `target.toml` and credential, run `bspent check && bspent init`, start `bspent run`, and run `bspent resume`.

## Boundaries

Use `bspent` when a duplicate write costs more than a missed write. Provider `Idempotency-Key` headers may expire and depend on callers reusing the same key, while scoped credentials restrict accessible endpoints without limiting cumulative admissions or spend. If provider controls already meet your needs, you may not need `bspent`.

`bspent` does **not** generate business identity, guarantee eventual execution or auto-retry uncertain writes, coordinate across multiple hosts, survive simultaneous loss of both state directory and witness file, detect restoration of an older matching state/witness pair, or enforce prompt/content policy.

## Architecture and Blood capability isolation

- **`core/` (`caps: []`, zero FFI):** Pure write-fence state machine, compile-time `linear struct PendingApproval -> ApprovedDispatch -> AuthorizedDispatch -> WriteTicket -> DispatchedLease`, `AuthorityKernel`, shared 3-phase eligibility kernel, C+ `action_basis` and 8-projection evaluator, compiled RFC 6901 closed nested JSON object selectors, keyset cursor codec, policy/approval/clock evaluators, SSRF `ip_guard`, unified circuit breaker and rate-limit policy, strict JSON parser, HTTP/1.1 encoder, and secret redaction.
- **`config/` (`caps: []`, zero FFI):** Unversioned `target.toml` parser (strict unknown-field rejection, compiled `body_bounds` / nested pointer trees / `402` refusal contracts, `work_key_template`, `[allowance]` body-field & implicit-unit modes, `approval`, `policy_digest`, static credential header warnings), request/preview projection, and brand-neutral `wf.idempotency.v1` derivation.
- **`runtime/` (explicit 10-symbol POSIX FFI allowlist, zero `std.Unsafe`):** `linear struct std.crypto.Secret<Vec<u8>>` credential custody with linear send-time secret binding, unified append-only `WF-WITNESS-3` external witness seal chain (`seal_seq`, `seal_commitment`), pure-Blood `pkg/bsqlite` 8-table `STRICT` WAL ledger (`PRAGMA application_id = WFEX`, `PRAGMA user_version = 3`) with `linear struct StmtBank` and fd-free `fstatat`/`fchmodat` WAL/SHM tightening, guarded HTTP/1.1 over `pkg/tls/io` + `pkg/http` (`linear struct SafeReadPool`), IPC v4 (`WFNT\x04`/`WFRQ`/`WFRP`) with `contract_version: 1`, and a single-reactor `std.sys.Poll`/`TimerHeap`/`Signals` daemon with non-blocking post-rotation continuation timers and native server-side `approve --wait`.
- **`cli/`:** 16-command CLI entry point (`init`, `check`, `preview`, `run`, `service`, `capabilities`, `call`, `withdraw`, `inspect`, `list`, `health`, `pause`, `resume`, `resolve`, `approve`, `deny`).

## Local verification and crash test

Run the self-contained offline verification suite from a source checkout (requires Blood `0.0.26`, no API credentials, and no network access once packages are fetched):

```sh
blood check --all-errors
blood lint core/ config/ runtime/ cli/
BLOOD_NO_VERDICT_CACHE=1 blood test
blood test -k "fuzz:" --seeds 0:250
blood test --guard=underflow
blood test -k "transport: vectored" --tsan
```

This runs 84 uncached tests including 14 exhaustive `pkg/verify` BFS concurrency/persistence/seal-chain models with 46 exact-identity fail-first mutation gates, executable golden contract suites, `@budget(max_heap_allocs: 0)` hot-path proofs, `std.sim.SimHost` disk-crash chaos on real `pkg/bsqlite`, offline real-TLS 1.3 boundary tests, seeded blind wire-only fault simulation, and real-process `SIGKILL` crash and recovery tests.

See [SECURITY.md](SECURITY.md) for trust boundaries, multi-account isolation setup, backup/recovery, and verification.

## License

MIT. See [LICENSE](LICENSE).
