# API reference

**What this page is for.** It lists every HTTP route and MCP tool of `dmem serve` in 0.5.11, with what each needs and one example that was run.
**Who reads it.** Backend engineers who write the integration.

Conventions:

- Base URL `$BASE` (the examples ran on `http://127.0.0.1:18095`). Default port of `dmem serve` is 8077.
- Every route except `/healthz` and `/readyz` needs `Authorization: Bearer <token>`. The examples send it as `-H @name.hdr`, a header file read by curl (curl 7.55 or newer). Create it without printing the token: `(umask 077; printf 'Authorization: Bearer %s\n' "$(cat name.tok)" > name.hdr)`. Do not write `-H "Authorization: Bearer $TOKEN"`: the token then shows in `ps` to every user of the host. `ana.hdr` holds Ana's token, `operator.hdr` the operator's, `adapter.hdr` the adapter's, `admin.hdr` the root admin's, `token.hdr` any token with the rights the example needs.
- Memory routes use `POST` with `Content-Type: application/json` (without it: 415). Body limit 512 KiB.
- Memory routes need a member token (tenant). The root admin token gets 401 there. `/admin/*` needs the root admin token.
- Optional headers on memory routes: `X-DM-Write-Scope`, `X-DM-Scopes` (adapter only), `X-DM-Project` (a project id that boosts records tagged `project:<id>`; a hint, never a refusal).
- Errors: `{"error":"..."}` with the statuses in [Identity and access](Identity-and-access).
- Output depends on the embedder where it ranks or scores. These runs used the real `bge-small-en-v1.5`.
- The examples assume `$TOKEN` holds a token with enough rights. Who may call what is in the last column.

Hooks and their budgets (the client side of governance) are covered in [Governance](Governance#hooks-best-practice).

## Open routes

| Route | Method | Answer |
|---|---|---|
| `/healthz` | GET | `{"status":"ok"}` while the process answers. |
| `/readyz` | GET | 200 `{"status":"ready","checks":{...}}`, or 503 with `"failing"`. With the admin token or `DM_METRICS_TOKEN` each check has a detail. |
| `/metrics` | GET | Prometheus text. Admin token or `DM_METRICS_TOKEN`; a member token gets 403, none 401. |
| `/capabilities` | GET | What this token can do. Needs a token. |

```bash
curl -s $BASE/readyz
# {"checks":{"data_dir":"pass","embedder":"pass","iam":"pass","shutdown":"pass","startup":"pass","vectors":"pass"},"status":"ready"}

curl -s $BASE/capabilities -H @scoped.hdr
# {"agent":null,"lint":true,"purge":true,"purge_admin_prefix":true,"purge_allowed":false,"purge_scope":true,"quiet_recall":true,"tenant":"hub","version":"0.5.11","write_scope":true,"write_scope_header":false}
```

`write_scope_header` is `false` for a scope-bound token (it ignores the header) and `true` for full-tenant and adapter tokens. `purge_allowed` tells whether `/purge` accepts this token.

## Read routes (member tokens)

| Route | Body | Answer |
|---|---|---|
| `POST /recall` | `query`, `limit` (default 6, max 1000), `as_of`, `valid` (epoch ms), `namespaces` (list of prefixes), `quiet` (keyword only, no access bump) | List of records. |
| `POST /recall_explain` | as `/recall` | `{"abs_cosine":0.62,...,"hits":[{"title","uri","kw_rank","vec_rank","cosine","floor_kept","drop_reason","final_rank","rrf",...}]}` |
| `POST /recall_expanded` | `query`, `limit`, `depth` (default 1, max 5) | `{"links":[...],"neighbors":[...]}`: hits plus linked records. |
| `POST /recent` | `limit` (default 10) | Newest, most important records. |
| `POST /persona` | `limit` per kind (default 5) | Persona and protocol records this token may see. |
| `POST /reminders` | `limit` | Open reminders. |
| `POST /latest_save` | none | `{"latest_save_ms":...}` |
| `POST /history` | `uri`, `limit` (default 20) | All versions of one record. |
| `POST /edges` | `uri` | Edges touching the record. |
| `POST /edges_all` | `limit` (default 5000, max 50000) | Edges the token can see. |
| `POST /neighbors` | `seeds` (uris), `depth`, `limit` | List of uris within `depth` hops. |

```bash
curl -s -X POST $BASE/recall -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"query":"annual leave","limit":3,"namespaces":["resources/policies"]}'
```

Bitemporal recall: `{"query":"...","as_of":1700000000000,"valid":1700000000000}` returns what the store believed at `as_of` and what was true at `valid` (`valid` defaults to `as_of`). `namespaces` restricts hits to folder prefixes.

## Write routes (member tokens)

Each save answers `{"scope":"<scope it was stamped with>","uri":"<uri>"}`.

| Route | Body |
|---|---|
| `POST /remember` | `text`, `namespace` (default `resources/notes`), `valid_from`, `valid_to` |
| `POST /log_decision` | `title`, `decision`, `context`, `rationale`, `namespace` |
| `POST /log_lesson` | `title`, `lesson`, `namespace` (default `agent/lessons`) |
| `POST /log_incident` | `title`, `impact`, `resolution`, `namespace` |
| `POST /log_runbook` | `title`, `steps`, `namespace` |
| `POST /log_convention` | `title`, `rule`, `namespace` |
| `POST /add_reminder` | `title`, `text`, `namespace` (default `agent/reminders`) |
| `POST /import` | `kind`, `namespace`, `title`, `body`, `created_ms` (operator only), `importance` (operator only) |
| `POST /invalidate` | `uri`, `valid_to` (epoch ms) |
| `POST /forget` | `uri` |
| `POST /link` | `from`, `to`, `rel` |
| `POST /unlink` | `from`, `to`, `rel` |

```bash
# a decision into the caller's scope
curl -s -X POST $BASE/log_decision -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"title":"Expense limit","decision":"Expenses over 500 need director approval","rationale":"audit finding","namespace":"resources/policies"}'
# {"scope":"","uri":"daimon://resources/policies/decision/expense-limit"}

# a record with its original date (operator, full-tenant token)
curl -s -X POST $BASE/import -H @operator.hdr -H 'Content-Type: application/json' \
  -H 'X-DM-Write-Scope: user:carol' \
  -d '{"kind":"memory","namespace":"resources/notes","title":"Carol note moved","body":"Carol note","created_ms":1797000000000}'
# {"scope":"user:carol","uri":"daimon://resources/notes/memory/carol-note-moved"}

curl -s -X POST $BASE/forget -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"uri":"daimon://resources/notes/memory/ana-team-lead-is-sam"}'
# {"forgotten":1}

curl -s -X POST $BASE/invalidate -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"uri":"daimon://resources/notes/memory/legacy-fact","valid_to":1750000000000}'
# {"invalidated":1}
```

`/forget` closes the record's system time: it leaves recall and stays in history. `/invalidate` ends its valid time at `valid_to`: recall at an earlier `valid` still finds it.

### Link and supersede

```bash
curl -s -X POST $BASE/link -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"from":"daimon://resources/notes/memory/ana-prefers-meetings-after-11am","to":"daimon://resources/notes/memory/ana-prefers-meetings-after-10am-and-likes-short-bullet-summa","rel":"supersedes"}'
# {"linked":1}
```

With `rel: "supersedes"` recall leaves out the old record while the new one is live. `POST /unlink` with the same body and `rel: "supersedes"` reverses it (`{"unlinked":1}`). With another `rel` it is an ordinary edge: `{"linked":1}` and `/edges` shows `{"from_uri","rel","to_uri"}`.

The MCP route can declare it at save time: `remember` and `log_decision` accept `supersedes: [uri, ...]`. Each uri must be a live record the caller can see and may supersede. We ran this on a tenant:

```bash
curl -s -X POST $BASE/mcp -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"remember","arguments":{"text":"Ana prefers meetings after 11am and one-line summaries.","supersedes":["daimon://resources/notes/memory/ana-prefers-meetings-after-10am-and-likes-short-bullet-summa"]}}}'
```

After that, `/recall` for "Ana meeting preferences" no longer returned the 10am record, `/recall` with an `as_of` before the save still did, and `/edges` showed a `supersedes` edge.

## Operator routes (full-tenant token, no agent label)

| Route | Body | Answer |
|---|---|---|
| `POST /lint` | `stale_days` (default 180), `similar` (0.3 to 1.0, default 0.8) | JSON report (see below). |
| `POST /purge` | `namespaces` (list of prefixes of whole path segments) | `{"purged":<versions>,"records":<records>}` |
| `POST /reindex_links` | `{}` | `{"linked":n,"pruned":n}` |
| `POST /reindex_mentions` | `dry_run` (bool) | `{"added":n,"found":n}` |

```bash
curl -s -X POST $BASE/lint -H @operator.hdr -H 'Content-Type: application/json' -d '{}'
```

The lint report has `by_kind`, `empty_body`, `links` (`refs`, `linked`, `missing_edge`, `unresolved`, `ambiguous`), `supersede_candidates` (`pairs`), `unused`, `session_start` (`records`, `chars`, `approx_tokens`) and `truncated`. A scoped token gets 403 `full-tenant token required for this operation`. `/purge` and the two reindex routes use `DM_LONG_REQUEST_TIMEOUT_SECS`. With the explicit-write-scope policy on, a `/purge` call needs `X-DM-Write-Scope;` (empty, global) because it counts as a write.

## Admin routes (root admin token)

| Route | Body | Answer |
|---|---|---|
| `POST /admin/tenant` | `tenant`, `label`, `display`, `agent`, `scope_read` (list), `scope_write`, `adapter`, `adapter_uncapped`, `no_global` | `{"tenant","token","agent","no_global"}`. The token is shown once. |
| `GET /admin/tenants` | none | List: `tenant`, `status`, `tokens`, `agents`, `require_explicit_write_scope`, `children`. |
| `POST /admin/tenant_policy` | `tenant`, `require_explicit_write_scope` (omit to read) | `{"require_explicit_write_scope":bool,"tenant":"..."}` |
| `POST /admin/revoke` | `target`: a token, or a tenant name | `{"revoked":n}` |
| `POST /admin/rm` | `target`: tenant | `{"removed":"<tenant>"}` (suspends and revokes its tokens) |
| `POST /admin/purge_tenant` | `target`: tenant (must be suspended) | `{"purged":true,"tenant":"..."}` |
| `POST /admin/purge_scope` | `tenant`, `scope` (never `''`) | `{"purged":n,"records":n}` |
| `POST /admin/purge` | `tenant`, `namespaces` | `{"purged":n,"records":n}` |
| `POST /admin/skills_import` | `tenant` plus the `/import` fields, `kind` must be `skill` | `{"scope":"","uri":"..."}` |

```bash
curl -s -X POST $BASE/admin/tenant -H @admin.hdr -H 'Content-Type: application/json' \
  -d '{"tenant":"hub","label":"u1","scope_read":["user:1"],"scope_write":"user:1","no_global":true}'
# {"agent":null,"no_global":true,"tenant":"hub","token":"dmem_..."}

curl -s $BASE/admin/tenants -H @admin.hdr
# [{"agents":"","children":[],"require_explicit_write_scope":false,"status":"active","tenant":"bench","tokens":1}, ...]

curl -s -X POST $BASE/admin/rm -H @admin.hdr -H 'Content-Type: application/json' -d '{"target":"hub"}'
# {"removed":"hub"}
```

`/admin/rm` and `/admin/purge_tenant` take `target`, not `tenant` (a body with `tenant` gets a 4xx deserialization error naming the missing `target` field). The admin CLI maps to these routes: see [Administration](Administration).

## Child token

`POST /token/child` is covered in [Identity and access](Identity-and-access#child-tokens). It is the only route that mints a token from a member token.

## MCP over HTTP: `POST /mcp`

The server speaks MCP (protocol `2025-03-26`, streamable HTTP, JSON answers, no sessions). Auth is the same bearer token. `GET /mcp` answers 405. A notification (no `id`) answers 202.

Methods we ran: `initialize` (its `instructions` field carries the persona and protocols this token may see, up to 5 of each kind), `tools/list`, `tools/call`, `prompts/list`.

Tools (13, from `tools/list`):

| Tool | Arguments | Notes |
|---|---|---|
| `recall` | `query`, `limit`, `as_of`, `valid_at`, `expand`, `full` | Answer is text in a `<daimon-memory>` fence. |
| `remember` | `text`, `kind`, `title`, `namespace`, `valid_from`, `valid_to`, `supersedes` | Refuses `kind=skill`. |
| `invalidate` | `uri`, `valid_to` | |
| `link` | `from`, `to`, `rel` | `rel: supersedes` supersedes. |
| `unlink` | `from`, `to`, `rel` | |
| `links` | `uri` | `(no edges)` when none. |
| `reindex_links` | none | Full-tenant token only. |
| `entity` | `kind`, `name`, `attrs`, `desc`, `namespace` | Kinds: org, engagement, product, solution_stack, person, framework, site. |
| `log_decision` | `title`, `decision`, `context`, `rationale`, `namespace`, `supersedes` | |
| `log_lesson` | `title`, `lesson`, `namespace` | |
| `log_incident` | `title`, `impact`, `resolution`, `namespace` | |
| `add_reminder` | `title`, `text`, `namespace` | |
| `forget` | `uri` | |

Prompts: `bootstrap` (persona, protocols and open reminders) and `recall`.

```bash
curl -s -X POST $BASE/mcp -H @token.hdr -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"recall","arguments":{"query":"expense approval","limit":2}}}'
# {"id":5,"jsonrpc":"2.0","result":{"content":[{"text":"<daimon-memory>\n[Recalled shared memory. ...]\n- (decision) Expense limit: ... [daimon://resources/policies/decision/expense-limit]\n</daimon-memory>","type":"text"}],"isError":false}}
```

The MCP tools go through the same scope guards as the REST routes (the same token, the same refusals, the same `X-DM-Write-Scope` and `X-DM-Scopes` headers on the HTTP request).

## CLI map

| CLI | Route |
|---|---|
| `dmem recall "q" [--limit N] [--as-of MS] [--valid-at MS] [--expand N] [--full] [--explain]` | `/recall`, `/recall_expanded`, `/recall_explain` |
| `dmem remember "text" [--namespace NS]` | `/remember` |
| `dmem log_decision --title T --decision D`, `log_lesson`, `log_incident`, `log_runbook`, `log_convention`, `add_reminder` | typed save routes |
| `dmem import <file or dir>` | `/import` |
| `dmem link FROM TO [--rel R]`, `unlink`, `links URI`, `neighbors` | link routes |
| `dmem history URI`, `forget URI`, `invalidate URI --valid-to MS` | same names |
| `dmem lint [--json] [--stale_days N] [--similar X]` | `/lint` |
| `dmem purge --namespace NS` | `/purge` |
| `dmem admin add\|list\|policy\|revoke\|rm\|purge_tenant\|purge_scope` | `/admin/*` |

Point a CLI call at a server with the `--endpoint` flag for that command (the token comes from `DM_TOKEN` or the config and is sent to that URL, so check it; do not `export DM_ENDPOINT` in a shell). With `DM_CONFIG=/dev/null` no local config is read. `--scope <s>` sends `X-DM-Write-Scope`.

Next: [Administration](Administration).
