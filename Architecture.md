# Architecture

**What this page is for.** It explains the parts of dm-lite and how they fit, so you can decide where it sits in your product.
**Who reads it.** Architects and backend engineers, before anything else.

dm-lite is the small, single-binary edition of the memory engine. The binary is `dmem`. It runs as a CLI, as an MCP server (`dmem mcp`) and as an HTTP server (`dmem serve`). A product uses the HTTP server.

## Parts

```
 your backend / agents                         dmem serve (one process)
 ---------------------                         ------------------------------------------
  HTTP + JSON  ---- bearer token ---->  auth -> rate limit -> tenant lookup
  MCP over HTTP (POST /mcp)                         |
                                                    v
                                     one lock per tenant
                                       |                         |
                          data/tenants/<tenant>.db        data/vectors/<tenant>/
                          (SQLite: records, edges,        (vector index, rebuilt from
                           full-text index)                the database when missing)

                          data/iam.db: tenants and hashed tokens (one file, whole server)
```

- **Server.** One process. It authenticates every request with a bearer token and maps the token to one tenant.
- **Tenant.** The hard boundary. One tenant is one SQLite database file and one vector index. Nothing crosses tenants.
- **Scope.** A label on each record, inside one tenant. It partitions the tenant by audience (for example one scope per user). See [Identity and access](Identity-and-access).
- **Embedder.** The model that turns text into a 384-number vector. It runs inside the server, so clients need no model. See [Embeddings and recall](Embeddings-and-recall).
- **IAM.** `iam.db` holds tenants and token hashes. A token is stored as a SHA-256 hash. The plain token is shown once, when it is minted.

The default data directory holds `iam.db`, `tenants/` and `vectors/`. This is what the test server for these pages produced:

```
data/iam.db  data/tenants/<tenant>.db  data/vectors/<tenant>/
```

## Records

A record is a piece of memory. Each record has:

- a **kind** (`memory`, `decision`, `agent_lesson`, `incident_summary`, `runbook`, `project_convention`, `reminder`, `persona`, `protocol`, `skill`, `service_topology`, `known_failure_mode`, `remediation_pattern`, `resource_summary`, `chunk`, and the entity kinds `org`, `engagement`, `product`, `solution_stack`, `person`, `framework`, `site`);
- a **namespace**, a path such as `resources/policies`;
- a **title** and a **body**;
- a **uri**, built as `daimon://<namespace>/<kind>/<slug of the title>`. Saving the same kind, namespace and title again replaces the record in place (a new version);
- a **scope** (empty string means the global scope).

Records are **append-only and bitemporal**. Two clocks are kept:

| Clock | Fields | Meaning |
|---|---|---|
| System time | `system_from_ms`, `system_to_ms` | When dm-lite learned the record, and when it stopped believing it. |
| Valid time | `valid_from_ms`, `valid_to_ms` | When the fact was true in the world. |

Nothing is overwritten. `forget` closes the system-time interval. `invalidate` ends the valid-time interval. Both keep history, and `recall` with `as_of` or `valid` reads the past. To erase for good, use a purge (see [Administration](Administration)).

## Recall pipeline

`POST /recall` runs these steps (`recall_hybrid` in `src/tools.rs`):

1. **Keyword channel.** SQLite FTS5 full-text search, scored by BM25.
2. **Vector channel.** Nearest neighbours of the query vector in the tenant's vector index, scored by cosine similarity.
3. **Visibility.** Both channels only return records the token may read (scope rules). For a restricted reader the vector search widens until it has enough visible hits, up to 1,024 slots.
4. **Relevance floor.** A vector hit needs an absolute cosine of at least 0.62. A relative gate (0.45 of the best hit of a channel) also trims weak tails. This is why an off-topic query returns nothing instead of weak matches. Switch it off with `DM_RECALL_FLOOR=0`.
5. **Fusion.** Reciprocal rank fusion (RRF) with k = 60 merges the two ranked lists.
6. **Signal nudge.** A bounded multiplier (at most 1.25) from importance, recency of last access and access count. It reorders near ties only.
7. **Supersession.** A record that a live newer record supersedes is left out.
8. **Limit.** The default limit is 6. The server caps it at 1,000.

The pool before the floor is `max(2 x limit, 10)` records per channel.

`POST /recall_explain` shows the candidates, ranks, scores and why each was kept or dropped.

## Graph links, supersession and lint

Records can be linked into a graph (`[[name]]` references in a body become `links` edges when you save; `link` adds typed edges; entities are graph nodes). A new record can **supersede** an old one, so recall leaves the old one out while history keeps it. `dmem lint` is a read-only hygiene report. All three are in [Links, supersession and lint](Links-supersession-and-lint).

## Concurrency model

- One process serves all tenants.
- **One lock per tenant.** Writes and reads of a tenant take its lock for the database work. Embedding runs outside the lock. A slow request in a tenant delays other requests of the same tenant. It does not delay other tenants.
- Embedding is bounded: `DM_EMBED_CONCURRENCY` record bodies and `DM_EMBED_QUERY_CONCURRENCY` queries at once (defaults printed at start: 2 and 2 on the test host).
- There is no replication and no automatic failover. See [Sizing and limits](Sizing-and-limits).

## Worked example

Start a server and make a tenant (the first block of [Quickstart: multi-user backend](Quickstart-multi-user-backend) shows how). Then, with a full-tenant token in `$TOKEN`:

```bash
curl -s -X POST $BASE/remember -H @token.hdr \
  -H 'Content-Type: application/json' \
  -d '{"text":"Leave policy: staff get 14 days of annual leave; apply through the HR portal.","namespace":"resources/policies"}'
```

```json
{"scope":"","uri":"daimon://resources/policies/memory/leave-policy-staff-get-14-days-of-annual-leave-apply-through"}
```

```bash
curl -s -X POST $BASE/recall -H @token.hdr \
  -H 'Content-Type: application/json' \
  -d '{"query":"how many days of annual leave","limit":3}'
```

The answer is a JSON list. Each item has `title`, `body`, `kind`, `namespace`, `scope`, `uri`, `importance`, `created_ms`, `system_from_ms`, `system_to_ms`, `valid_from_ms`, `valid_to_ms` and `tags`.

Output depends on the embedder. These runs used the real `bge-small-en-v1.5` model (it was cached on the test host).

Next: [Identity and access](Identity-and-access). Related: [Save, recall, and time travel](Save,-recall,-and-time-travel) for the everyday commands, [Embeddings and recall](Embeddings-and-recall) for the model, [Sizing and limits](Sizing-and-limits) for what one process can carry.
