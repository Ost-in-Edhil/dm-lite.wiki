# Identity and access

**What this page is for.** It lists every kind of token, what each can read and write, and the scope rules the server enforces.
**Who reads it.** Security reviewers, backend engineers and operators. Read it before you give any token to a service or a model.

dm-lite has no passwords and no user directory. It has **tokens**. The server maps a token to one tenant and a set of rights. Your product keeps its own users and decides which token each user gets (see [Multi-user patterns](Multi-user-patterns)).

A token looks like `dmem_` plus 40 hex characters (160 random bits). The server stores only its SHA-256 hash. Examples below use `$TOKEN` for a token you hold. Keep tokens in files with mode 0600 or in a secret store, never in code or logs.

## Terms

- **Global scope.** The scope named `''` (empty string). Records here are shared.
- **Read scopes.** The set of scopes a token may read. The global scope is always readable, unless the token is `no_global`.
- **Write scope.** The one scope a token's writes are stamped with.
- **Full-tenant token.** A token with no scope settings. It reads every scope of its tenant.
- **Scope-bound token.** A token minted with `--scope-read` or `--scope-write`. The server fixes what it reads and writes.

## Token types

| Type | How it is made | Reads | Writes |
|---|---|---|---|
| **Root admin** | `DM_ADMIN_TOKEN` in the server environment (at least 16 characters). **Always set `DM_ADMIN_TOKEN` before the first start.** With none set, on a fresh data dir the server generates a bootstrap token, **prints it to stderr** (your service log) and writes it to `admin.token` beside `iam.db`. That token stays valid after you set `DM_ADMIN_TOKEN` later, until you revoke it (with a body file, not an argument: [Tenants and users](Tenants-and-users#revoke-and-rotate); then delete the file). The server prints a warning that names the file. | Nothing. It has no tenant, so memory routes answer 401. | Nothing. It runs `/admin/*`, `/metrics` and the detail of `/readyz`. |
| **Full-tenant, no agent label** ("one-time operator token") | `dmem admin add <tenant>`. It prints the token once. Or the env var `DM_TOKEN_<TENANT>=<secret>` (at least 16 characters). | Every scope, including the `agents/` trees. | Global by default. Any scope with the `X-DM-Write-Scope` header. |
| **Agent-labelled** | `dmem admin add <tenant> --agent <name>`, or `DM_TOKEN_<TENANT>__<AGENT>`. | Every scope except other agents' `agents/<other>/` trees. | As full-tenant, but it cannot import persona or protocol records, cannot `/purge`, cannot run `/lint` or `reindex_*`. Writes carry an `author:<agent>` tag. **It can still `forget`, `invalidate` or supersede the operator's persona, protocol and SOP records outside `agents/`** (we ran it: an agent-labelled token's `/forget` of a protocol answered `{"forgotten":1}`). |
| **Scope-bound, read and write** | `--scope-read <s>` (repeat the flag for more scopes) and `--scope-write <s>`. | Its read scopes, its write scope and the global scope. | Its write scope only. **If minted with `--scope-write ''`, that scope is the global scope: a global writer.** |
| **Scope-bound, read-only** | `--scope-read` with no `--scope-write`. | As above. | Nothing. |
| **`no_global`** | Add `--no-global` to a scope-bound token. | Its own scopes only. The global scope is hidden, including persona and protocol. | Its write scope. It cannot be minted with write scope `''`. |
| **Adapter, capped** | `--adapter --scope-read <s> ...`. The read scopes are its cap. | Per request: the scopes named in `X-DM-Scopes`, cut to the cap, plus the global scope. | Per request: the scope in `X-DM-Write-Scope`, only inside the cap. Global writes are refused. No header means read-only. |
| **Adapter, uncapped** | `--adapter --adapter-uncapped`. **Do not use it for a multi-user product.** | Any scope the request names, in any tenant scope. | Any scope the request names, **including global** (an empty `X-DM-Write-Scope` is a global write). One proxy bug or one leaked token exposes every user and lets the holder write text that every user's recall returns. |
| **Child** | `POST /token/child` with an adapter token. | Inside the parent's cap. | Inside the parent's cap. |
| **Metrics** | `DM_METRICS_TOKEN` in the environment (at least 16 characters). | Nothing. | Nothing. It reads `/metrics` and `/readyz` detail. |

Notes:

- `--adapter` without `--scope-read` is refused unless you add `--adapter-uncapped`. We ran it: the server answers `an adapter token needs scope_read (its cap); pass adapter_uncapped for an uncapped adapter`.
- `--scope-read` is repeatable. A comma list is **one** scope name with a comma in it. Use `--scope-read user:ana --scope-read user:ben`.
- Tokens from `DM_TOKEN_*` variables are always full-tenant. They live outside `iam.db`, so `dmem admin revoke` cannot remove them: remove the variable and restart. Scoped and adapter tokens exist only in `iam.db`.
- `no_global` needs `--scope-read`. An uncapped adapter cannot be `no_global`.
- **Never mint `--scope-write ''` for a user token.** The server accepts it: the mint prints `write: '' (global)` and the token's saves go to the global scope, where every scoped reader sees them. We ran it and a `/remember` with that token answered `{"scope":"",...}`. A header cannot make a scope-bound token write global; only the mint can.

### Child tokens

An adapter token can mint a short-lived token that is narrower than itself.

```bash
curl -s -X POST $BASE/token/child -H @adapter.hdr \
  -H 'Content-Type: application/json' \
  -d '{"ttl_secs":3600,"scope_read":["user:ana"],"scope_write":"user:ana","label":"session-1"}'
```

```json
{"expires_ms":1797126811965,"token":"dmem_..."}
```

Rules (from `src/iam.rs`, and each refusal below was run):

- `ttl_secs` is 1 to 86,400. Otherwise 400 `ttl_secs must be 1 to 86400`.
- `scope_read` has 1 to 64 non-empty scopes. `scope_write` must be one of them. Never the global scope.
- Scopes must sit inside the parent's cap: otherwise 403 `a child token stays inside its parent's scope cap`.
- Only an adapter mints: a full-tenant token gets 403 `only an adapter token mints child tokens`. A child cannot mint.
- A parent has at most 256 live children (the 257th gets 429).
- The body accepts only `ttl_secs`, `scope_read`, `scope_write`, `label`, `no_global`. Any other field is refused (400).
- A child ends when its time runs out, or when its parent is revoked, or when the tenant is suspended. A child counts against its parent's rate budget.
- The answer carries `Cache-Control: no-store`.

## What a scoped token can and cannot do

Run against a tenant with the global record "Leave policy..." and one personal note each for Ana and Ben:

```bash
# Ben asks about Ana's note: nothing comes back.
curl -s -X POST $BASE/recall -H @ben.hdr -H 'Content-Type: application/json' \
  -d '{"query":"Ana meeting preferences","limit":5}'
# []

# Ana asks about shared policy: she gets the global record.
curl -s -X POST $BASE/recall -H @ana.hdr -H 'Content-Type: application/json' \
  -d '{"query":"how many days of annual leave","limit":3}'
# one hit, "scope":""

# Ana tries to retract the global record.
curl -s -X POST $BASE/forget -H @ana.hdr -H 'Content-Type: application/json' \
  -d '{"uri":"daimon://resources/policies/memory/leave-policy-staff-get-14-days-of-annual-leave-apply-through"}'
# {"error":"record not found in this identity's write scope"}
```

A scope-bound token **can**:

- read its read scopes, its write scope and the global scope;
- save, `forget`, `invalidate`, `link` and `unlink` records in its own write scope;
- supersede records it owns;
- import records (`/import`) without `created_ms` and without raising importance.

A scope-bound token **cannot**:

- write the global scope, unless it was minted with `--scope-write ''` (see the note above). A header cannot change this: `X-DM-Write-Scope` is ignored for scope-bound tokens (we sent an empty one and the record landed in the token's own scope);
- retract, invalidate or link records of another scope or of the global scope;
- import `persona`, `protocol` or `skill` records (400 `persona and protocol records are set by the operator`);
- set `created_ms` (400 `created_ms is set by the operator`) or raise importance;
- run `/purge`, `/lint`, `reindex_links`, `reindex_mentions` (403 `full-tenant token required for this operation`);
- call any `/admin/*` route (403 `admin token required`);
- mint tokens (only an adapter mints child tokens, nothing mints member tokens).

A read-only token's write answers `this identity has no write scope (writes are read-only for this token)`.

### What a scoped token still sees

- **The global scope.** Every scope-bound or adapter token reads all global records (house rules, persona, protocol, shared memory) unless it is `no_global`. Do not put private text in the global scope. We ran a `no_global` token: the same global query returned `[]`, and `/persona` returned `[]`.
- **Existence of shared uris.** Scope hides content. A link refused because another scope holds the same uri answers like a missing record: `edge endpoint not found (or not visible to this identity): <uri>`. See "uri collision" below.
- **Timing and counts.** Whether other scopes' records change the timing or the counts of a reader's results is **not verified** (see [Open points](Open-points)).

## The `X-DM-Write-Scope` header

A full-tenant token may name the scope of its write with `X-DM-Write-Scope: <scope>`. An empty value means a deliberate global write. In curl, `-H 'X-DM-Write-Scope: '` drops the header, so send an empty header with `-H 'X-DM-Write-Scope;'`. The CLI form is `dmem --scope <scope> ...` (or `DM_WRITE_SCOPE`), and `dmem --scope '' ...` for global.

A scope name must be printable ASCII with no comma. A bad value (a comma, a repeated header) is refused with 400 on every route, never read as absent:

```bash
curl -s -X POST $BASE/remember -H @full.hdr -H 'Content-Type: application/json' \
  -H 'X-DM-Write-Scope: a,b' -d '{"text":"bad"}'
# {"error":"X-DM-Write-Scope must be one scope of printable ASCII text without commas ('' = global)"}
```

Every save reply carries the `scope` it was stamped with, so a client can check where a write landed.

## Explicit-write-scope policy

By default a full-tenant token that sends no header writes to the global scope. That is easy to do by mistake in a multi-user product. The operator can switch it off per tenant:

```bash
dmem admin policy hub --require-explicit-write-scope true
```

```
tenant 'hub': require_explicit_write_scope = true (full-tenant writes must name their scope: dmem --scope <s>, '' = global)
```

From then on a full-tenant write with no header is refused with 400 `this tenant requires an explicit write scope`. A write with a named scope, or with the empty header, works. Reads, scope-bound tokens and adapters are unaffected (we checked: Ana's scoped write on the policy tenant still stamped `user:ana`). On a policy tenant, operations that need a full-tenant identity (`lint`, `purge`, `reindex_*`, persona and protocol import) also need a named scope, for example `dmem --scope '' lint`. Run `dmem admin policy <tenant>` with no flag to read the setting. The server reads the policy on every request, so a change applies at once. With `--allow-env-only` (no IAM database) no policy is enforced.

## Adapter requests

An adapter token is for a trusted service (a proxy) that knows who the signed-in user is. The proxy sets two headers per request:

| Header | Meaning |
|---|---|
| `X-DM-Scopes: user:ana,user:ben` | The scopes this request may read (comma list). Cut to the token's cap. Missing means global only. |
| `X-DM-Write-Scope: user:ana` | The scope this request writes to. Must be inside the cap. Missing means the request is read-only. |

We ran these against a capped adapter (cap `user:ana`, `user:ben`):

| Request | Result |
|---|---|
| Read with `X-DM-Scopes: user:ana` | Ana's records and global records. |
| Read with no header | Global only (empty for a query that matches nothing global). |
| Read with `X-DM-Scopes: user:zed` (outside the cap) | `[]`. The scope is dropped. |
| Write with `X-DM-Write-Scope: user:ana` | `{"scope":"user:ana",...}` |
| Write with `X-DM-Write-Scope: user:zed` | 400 `write scope 'user:zed' is outside this adapter token's scope cap` |
| Write with an empty `X-DM-Write-Scope` | 400 `this adapter token's scope cap does not cover global writes` |
| Write with no header | 400 `this identity has no write scope (writes are read-only for this token)` |

An adapter is trusted: whoever sets its headers chooses the scope, inside the cap. Keep it in your backend. Never give it to a model.

**What the cap does:** it cuts every read scope and refuses every write scope outside the list, and it refuses global writes. A bug in your proxy that names `user:zed` is stopped by the server if `user:zed` is not in the cap. **What the cap does not do:** it does not check who the signed-in user is. Inside the cap, whoever sets the headers reads and writes any listed scope. A leaked adapter token exposes every scope in its cap. `X-DM-Scopes` is split on commas, so build it only from ids you validated (a full match of `^[A-Za-z0-9_-]+$`, for example `re.fullmatch` in Python): an id such as `ana,user:ben` would name two scopes. The cap changes only by minting a new adapter and revoking the old one.

## Persona, protocol, skill: operator records

`persona`, `protocol` and `skill` records steer every agent at session start. Only an operator can **write or import** them (but see the mutation note below):

- `persona` and `protocol`: only an unlabelled full-tenant token (`/import`). An agent-labelled token gets 400 `agent-labelled identities cannot import persona or protocol records`. A scoped token gets 400 `persona and protocol records are set by the operator`.
- `skill`: no tenant token over HTTP, full tenant included. The operator uses the root admin route `POST /admin/skills_import` or `dmem skills import <dir>` (see [Administration](Administration)).

**Mutation is not operator-only.** The server checks the `agents/` tree and the write scope when a token retracts a record, not the record's kind. An agent-labelled full-tenant token can `forget`, `invalidate` or supersede the operator's persona, protocol and SOP index (we ran a `/forget` of a protocol with an agent-labelled token: `{"forgotten":1}`, and `/persona` then returned `[]`). A scope-bound token cannot, unless it was minted as a global writer with `--scope-write ''` (then it can retract global records, governance included): it gets `record not found in this identity's write scope`. Where governance must hold, give agents scope-bound tokens (a read scope plus its own write scope), not agent-labelled full-tenant tokens. The operator can restore a retracted rule by re-importing it, and `history` shows each version with its times. It shows **when, not who**: a `forget` only closes the system time of the record, a supersession edge stores no actor, and only saves made by an agent-labelled token carry an `author:<agent>` tag. dm-lite keeps no other record of who retracted a rule. Your own change process (a repository of the rule files, with reviews) is the audit trail.

Agent labels isolate the `agents/<name>/` tree from other **agent-labelled** tokens (an unlabelled full-tenant token reads every tree) and attribute writes. They are **not** an access list: everything outside `agents/` is one shared pool for every full-tenant token.

## Rate limit and timeouts

- Each token: 600 requests a minute, burst 120. Set `DM_RATE_PER_MIN` or `dmem serve --rate-per-min N`. 0 turns it off.
- A request with no token that resolves: 60 a minute per socket IP (the peer address, never `X-Forwarded-For`). Behind a reverse proxy this means all anonymous requests share the proxy's address. This gate covers the memory and admin routes. `/capabilities`, `/readyz` and `/metrics` check tokens outside it (and outside the refusal log), so keep `DM_TOKEN_*` and `DM_METRICS_TOKEN` values long and random.
- Over budget: 429 with `Retry-After` in seconds. We ran a server with `--rate-per-min 6`: six requests passed, the seventh and eighth got 429.
- A child token charges its parent's budget.
- Each 401, 403 and 429 writes one stderr line such as `dmem serve: refused kind=429 route=/recall fp=0f09ba4a tenant=<tenant> count=1`. `fp` is the first 8 hex of the token hash. The token, headers, body and query string are never logged. Error-path lines of the form `dmem serve: refused: <message>` can contain a record uri, and a uri holds the slug of the record's title or first words, so treat the server log as sensitive.
- Request body: at most 512 KiB. No valid token: 401 before the body is read.
- A request longer than `DM_REQUEST_TIMEOUT_SECS` (default 60) gets 408. Bulk routes (`/import`, `/purge`, `/reindex_links`, `/reindex_mentions`, `/admin/*`) use `DM_LONG_REQUEST_TIMEOUT_SECS` (default 3600). A 408 means the outcome is unknown. Do not retry an import or a purge blindly.
- Headers must arrive within `DM_HEADER_TIMEOUT_SECS` (default 10).

## Transport security

- `dmem serve` refuses plain HTTP on a non-loopback address unless `--allow-insecure-http`. **Never use that flag in production.** Plain HTTP is for a loopback address only.
- HTTPS: `--tls-cert` and `--tls-key`, or `--tls-generate` (a self-signed certificate under `<data>/tls/`, with `--tls-san <name>` for each name clients use). We ran `--tls-generate --tls-san localhost` and `curl --cacert <data>/tls/cert.pem https://localhost:<port>/healthz` answered `{"status":"ok"}`. Without `--cacert` curl failed (code 000).
- Clients always verify the server certificate. For a self-signed server: `dmem login <url> --ca-cert <cert.pem>`.
- **mTLS (client certificate).** The client can present a certificate: `dmem login <url> --client-cert <pem> --client-key <pem>`, or `DM_CLIENT_CERT` and `DM_CLIENT_KEY`. The key file must be mode 0600, owned by you, not a symlink. `dmem doctor` shows the certificate, its expiry and a warning within 30 days. **`dmem serve` does not ask for client certificates** (it has no such flag). To enforce mTLS, run a reverse proxy that requires the client certificate **on the same host** and forwards to `dmem serve` on `127.0.0.1`. This is safe only on a host with no other users or untrusted processes: any local user or process can connect to `127.0.0.1:<port>` directly and skip the proxy's certificate check. dm-lite has no unix-socket listener (checked in `src/server.rs`), so on a shared host use a host firewall rule that limits the port, or put dm-lite on its own host with its own TLS and a firewall that admits the proxy only. Do not forward over the network in plain HTTP: that needs `--allow-insecure-http`, the bearer tokens would cross the network in clear text, and anyone who can reach the dmem port would skip the proxy's certificate check. If the proxy must be on another host, give `dmem serve` its own TLS (`--tls-cert`, `--tls-key`) and open its port to the proxy's address only in a firewall. A proxy-side setup is yours to test.
- Files: the server runs with umask 077, so databases, vector index and the TLS key are owner-only.

## Errors you will meet

| Status | Meaning |
|---|---|
| 400 | A guard refused the call. The body has the rule: `{"error":"..."}`. An agent-labelled token gets 400, not 403, on `/lint` and `reindex_*`. |
| 401 | Missing, unknown, revoked or admin-only token on a memory route. |
| 403 | Valid token without the right: an admin route, `/metrics`, `/purge` for an agent-labelled token, `/lint` and `reindex_*` for a scope-bound token. |
| 404 | Unknown or purged tenant on an admin route. |
| 408 | Request timeout. Outcome unknown. |
| 415 | Missing `Content-Type: application/json`. |
| 429 | Rate limit. Wait `Retry-After` seconds. |
| 503 | Shutting down, or the tenant's vector backfill still runs. |

Next: [Multi-user patterns](Multi-user-patterns).
