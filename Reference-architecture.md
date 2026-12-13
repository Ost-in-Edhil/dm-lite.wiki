# Reference architecture: a multi-user product with AI agents

**What this page is for.** It describes one concrete design for a product used by many signed-in people, with an AI assistant and a few bots, on top of dm-lite. It shows who holds which token and why the model never holds a broad one.
**Who reads it.** Architects and security reviewers. The commands were run on a local test server; the product, proxy and model in the diagram are yours.

The product here is generic: an internal workspace app for a company's staff, with an AI assistant that remembers things per person and knows shared company knowledge. Nothing in this design is specific to one organisation.

## Design in one picture

```
 staff browser
     |  sign in (your identity provider)
     v
 product backend  --- user id from the session --->  partition proxy (small service you write)
                                                         |  holds ONE adapter token (capped)
                                                         |  sets X-DM-Scopes / X-DM-Write-Scope
                                                         |  from the signed-in user, never from the model
 model / agent <--- tool calls: recall, remember ---------+
 (holds no dmem token)                                    v
                                                    dmem serve : one tenant for the product
                                                       scope user:<id>   one per signed-in person
                                                       scope ''          global: shared knowledge
 operator (you)  --- full-tenant operator token (kept off the product path) ---> persona, protocols, skills
 bots (digest, importer) --- their own adapter or scoped tokens ---> scopes they need
```

## The pieces

| Piece | What it is | Token it holds |
|---|---|---|
| **One tenant for the product** | A single dm-lite tenant, for example `workspace`. | none |
| **One scope per signed-in user** | `user:<stable id>`. The user's notes, preferences, tasks. | none |
| **Global scope** | Shared knowledge: policies, FAQs, protocols, runbooks. Readable by every scoped token (unless `no_global`). | none |
| **Partition proxy** | A small service between the product and dm-lite. It maps the signed-in user to a scope and calls dm-lite. | A capped adapter token. |
| **The model or agent** | Calls memory only through the proxy, as tools: `recall`, `remember`. | No dmem token. |
| **Adapter tokens for bots** | A nightly digest bot, an importer. One token each, capped to the scopes it needs. | Own adapter or scoped token. |
| **Operator** | A person with a full-tenant token, no agent label. Writes persona, protocols and skills in the global scope. | Operator token, off the product path. |
| **Root admin** | Creates tenants and tokens. | Root admin token, in a secret store. |

## Why a proxy, and why the model holds no token

A model can be tricked (prompt injection) or tuned badly. Anything it holds, it can leak or misuse. dm-lite enforces scope **from the token and the headers**, not from the model's words. So:

- The proxy takes the user id from the signed-in session, **not from the request body or the model**, and puts it in `X-DM-Scopes` and `X-DM-Write-Scope`.
- The adapter token is **capped** to the user scopes. A bug that names another scope outside the cap is cut by the server.
- The model never sees a dmem token, so it cannot ask for another user's scope. It calls the proxy's tool endpoints, which add the headers.
- If a component must hold a token (an agent process on a user's machine), give it a **child token**: a short-lived token inside the adapter's cap. If it leaks, it dies at its `ttl_secs`.

What the cap cannot do: it cannot tell a signed-in user from an impostor. If your proxy is wrong about who the user is, dm-lite serves that wrong scope. The proxy is a trust point. Keep it small, and test it with two users.

## Setup, with commands run on the test server

**1. Tenant and tokens (root admin).**

```bash
# the operator token: full-tenant, no agent label
dmem admin add workspace --label operator
# the proxy's adapter token, capped to the user scopes it may ever serve
dmem admin add workspace --label proxy --adapter --scope-read user:ana --scope-read user:ben
# a bot that works inside one user's scope only (here Ana's; it cannot read shared text)
dmem admin add workspace --label digest-bot-ana --scope-read user:ana --scope-write user:ana --no-global
# every operator write must name its scope
dmem admin policy workspace --require-explicit-write-scope true
```

An adapter's cap is fixed when it is minted. Mint the adapter with the full list of scopes, and re-mint it (deploy, then revoke the old one) when people join. **Do not use an uncapped adapter** (`--adapter-uncapped`): it reads any scope a request names and writes any scope including global, so one proxy bug or one leaked token exposes everyone and allows planting text in every user's recall. The cap cuts reads to the list, refuses writes outside it and refuses global writes. It does not check who the user is: inside the cap, the proxy's headers decide. To confirm: how long a cap list can be (we ran two scopes).

**2. Governance in the global scope (operator).**

```bash
dmem --scope '' import rules/persona.md      # persona, protocols, SOP index
dmem skills import ./skills                  # skills: needs the root admin token
```

Only the operator can **import** `persona`, `protocol` and `skill` records. Users and agents cannot plant them (we ran each refusal: [Governance](Governance)). Mutation is a different matter: an agent-labelled full-tenant token can `forget` or supersede them, so give agents scope-bound tokens, not agent-labelled full-tenant ones, where the rules must hold. Keep this path outside the product: a pipeline job, or an operator's laptop.

**3. Per request, in the proxy.** For the signed-in user `ana`:

```bash
# recall
curl -s -X POST $BASE/recall -H @adapter.hdr -H 'Content-Type: application/json' \
  -H 'X-DM-Scopes: user:ana' -d '{"query":"Ana meeting preferences","limit":5}'
# remember
curl -s -X POST $BASE/remember -H @adapter.hdr -H 'Content-Type: application/json' \
  -H 'X-DM-Scopes: user:ana' -H 'X-DM-Write-Scope: user:ana' -d '{"text":"Ana team lead is Sam."}'
```

Results we saw: Ana's read returned Ana's note and no one else's; a write for `user:zed` (outside the cap) returned `write scope 'user:zed' is outside this adapter token's scope cap`; a global write returned `this adapter token's scope cap does not cover global writes`; a read with no header returned global records only. See [Identity and access](Identity-and-access).

**4. A session token for a client-side agent (optional).**

```bash
curl -s -X POST $BASE/token/child -H @adapter.hdr -H 'Content-Type: application/json' \
  -d '{"ttl_secs":3600,"scope_read":["user:ana"],"scope_write":"user:ana","label":"session-1"}'
```

The agent then calls dm-lite directly with the child token. It reads only `user:ana` and global, writes only `user:ana`, and expires in an hour.

## What each party can and cannot do

| Party | Can | Cannot |
|---|---|---|
| Model (via proxy) | Recall and save inside the signed-in user's scope; read global knowledge. | Name another scope, write global, import persona, protocol or skill, call admin routes. |
| Proxy | Read and write any scope in its cap, per request. | Write global (capped adapter), mint member tokens, read outside the cap. |
| Bot | Read and write the scopes in its own token. | Read global (if `no_global`), write other scopes. |
| Operator | Read all scopes, write global or any named scope, import governance records, lint, purge by namespace. | Mint tokens or run admin routes. |
| Root admin | Create tenants and tokens, purge scopes and tenants, read metrics. | Read memory. |

## Lifecycle

- **A new person signs in the first time:** nothing to do in dm-lite. The scope exists when the first record is written. If you use a capped adapter, the person's scope must be in the cap.
- **A person leaves:** remove them in the product. Then, in this order ([Tenants and users](Tenants-and-users)): stop every writer that can name the scope: the user's token, bots, full-tenant and agent-labelled tokens, `DM_TOKEN_*` env tokens and any uncapped adapter (mint a new adapter without the scope, deploy, revoke the old one, which also ends every child token), `dmem admin purge_scope workspace user:<id>`, and purge again until it prints `erased 0`. Live tokens can otherwise write into the scope after the first purge.
- **A proxy token leaks:** mint a new adapter, deploy it, revoke the old one. Children of the old one die with it.
- **Rules change:** the operator re-saves the protocol under the same title and checks it with `recall --explain` ([Governance](Governance)).
- **Hooks off:** the product's agents get rules from the server side (`POST /mcp` `initialize` instructions, or the proxy injecting them), so governance lives in one place. See "Hooks: best practice" in [Governance](Governance#hooks-best-practice).

## Failure and risk table

| Risk | Effect | Control |
|---|---|---|
| Proxy trusts a user id from the model or request body | One user reads another's scope. | Take the id only from the session. Test with two users. |
| Adapter token leaks | Anyone with it reads and writes any scope in the cap. | Cap it, keep it in a secret store, rotate, revoke. Hand children (short-lived) to anything outside the backend. |
| Private text saved in the global scope | Every scoped token reads it. | Operator-only writes to global; explicit-write-scope policy on; `no_global` for tokens that must not see shared text. |
| Shared global text carries a prompt injection | Every agent that recalls it sees it. | Only operators write global, and no user token is minted with `--scope-write ''`; review before import; `dmem lint`. |
| Server or disk lost | Service down; recent writes lost. | Backups, tested restore. dm-lite has no replication ([Sizing and limits](Sizing-and-limits)). |
| One slow request | Delays the whole tenant (one lock). | Keep bulk jobs off-hours; consider a tenant per department. |
| A person's data must be erased | Remains in backups. | Purge, then a backup retention policy. |

Next: [Quickstart: multi-user backend](Quickstart-multi-user-backend).
