# Multi-user patterns

**What this page is for.** It compares the two ways to serve many users (one tenant with a scope per user, or one tenant per team) and shows how to wire the scope-per-user pattern.
**Who reads it.** Architects choosing the data model, and backend engineers building the token layer.

## The choice

| | One tenant, scope per user, shared global scope | One tenant per team or department |
|---|---|---|
| Shared knowledge | Global scope. One copy. | Copy it into each tenant, or leave it out. |
| Isolation between users | Scope rules enforced by the server. | Between teams, hard (separate database and vector index). Between users of one team tenant, scope rules only. |
| Isolation between teams | Scope rules only. | Hard. |
| Lock | One lock for everybody. A slow request delays all users. | One lock per team. |
| Recall cost | Grows with all records in the tenant (see [Sizing and limits](Sizing-and-limits)). | Grows with the team's records only. |
| Erase one person | `dmem admin purge_scope <tenant> <scope>`. | Same, inside the team tenant. |
| Erase a whole team | Purge each scope. | `dmem admin rm` then `purge_tenant`. |
| Backup and restore | One database to back up. | One database per team. |
| Cross-user search by an admin or a service | A full-tenant token reads every scope. | Not possible across tenants. |
| Tokens to manage | One per user, or one adapter for a proxy. | One or more per tenant. |

**Our advice for about 300 staff.** Start with one tenant, one scope per user and a global scope for company knowledge. It is inside the tested range ([Sizing and limits](Sizing-and-limits)). Use a tenant per department only when a department needs hard isolation or its own erase and backup cycle. A tenant is the only boundary that does not depend on your proxy being correct.

A rule that stays true in both models: **a tenant is a trust boundary; a scope is a partition.** Scope code is part of the same process and the same database. Do not put people who must be hard-isolated from each other in one tenant.

## Pattern A: scope per user

```
 browser / app --> your backend --> proxy --(adapter token + X-DM-Scopes)--> dmem serve --> tenant "hub"
                       |                                                          scope user:ana, user:ben, ...
                       +--> model / agent  (holds a child token, or no token at all)  global scope: company knowledge
```

Scope naming is yours. We use `user:<id>` with a stable id (not an email that can change). Other names work, such as `dept:finance` or `room:ops`.

### Steps

1. Create the tenant and an adapter token capped to the user scopes (operator, once):

   ```bash
   dmem admin add hub --label proxy --adapter --scope-read user:ana --scope-read user:ben
   ```

   The cap lists every scope the proxy may ever name. **Use a capped adapter only.** Re-mint it with the new scope list when people join, deploy it, and revoke the old one. Do not use an uncapped adapter (`--adapter-uncapped`): it reads any scope a request names and writes any scope including the global one, so one proxy bug or one leaked token exposes all users and lets the holder plant text in every user's recall. The cap cuts reads and refuses writes outside the list and global writes; it does not check who the signed-in user is. To confirm: whether a cap with 300 scopes is practical; we ran two.

2. Put company knowledge in the global scope, as an operator, with a full-tenant token:

   ```bash
   curl -s -X POST $BASE/remember -H @operator.hdr -H 'Content-Type: application/json' \
     -d '{"text":"Leave policy: staff get 14 days of annual leave; apply through the HR portal.","namespace":"resources/policies"}'
   ```

3. For each request from signed-in user `ana`, the proxy calls dm-lite with the adapter token and her scope. **Validate the user id first** (a full match of `^[A-Za-z0-9_-]+$`) and build the header only from the validated id: `X-DM-Scopes` is split on commas, so an id that contains a comma names extra scopes (a capped adapter still cuts them to its cap, but every scope in the cap is then readable). The quickstart client does this.

   ```bash
   # read
   curl -s -X POST $BASE/recall -H @adapter.hdr -H 'Content-Type: application/json' \
     -H 'X-DM-Scopes: user:ana' -d '{"query":"Ana meeting preferences","limit":5}'
   # write
   curl -s -X POST $BASE/remember -H @adapter.hdr -H 'Content-Type: application/json' \
     -H 'X-DM-Scopes: user:ana' -H 'X-DM-Write-Scope: user:ana' -d '{"text":"Ana team lead is Sam."}'
   # {"scope":"user:ana","uri":"daimon://resources/notes/memory/ana-team-lead-is-sam"}
   ```

4. If a model or agent calls dm-lite itself, do not give it the adapter token. Mint a child token for the session:

   ```bash
   curl -s -X POST $BASE/token/child -H @adapter.hdr -H 'Content-Type: application/json' \
     -d '{"ttl_secs":3600,"scope_read":["user:ana"],"scope_write":"user:ana","label":"session-1"}'
   ```

   The child reads and writes only `user:ana` (and global, unless `no_global`), and dies in an hour. Alternative without an adapter: mint one scope-bound token per user (`--scope-read user:ana --scope-write user:ana`). Prefer the adapter with child tokens. If you do keep per-user tokens, keep them in a secret store, not in an application table or its backups: a token is a bearer secret with no expiry, and a database dump would hand out every user's memory. Never mint `--scope-write ''` for them (it makes a global writer).

5. Optionally require explicit scopes for operator tokens: `dmem admin policy hub --require-explicit-write-scope true`.

Which token type fits which caller:

| Caller | Token |
|---|---|
| Your proxy | Capped adapter. Never uncapped. |
| A model or agent, one session | Child token of the adapter. |
| A long-running per-user agent | Scope-bound token, one per user. |
| A report that must not see shared text | `--no-global` scope-bound token. |
| An operator or a back-office job | Full-tenant token, with the explicit-write-scope policy on. |

## Uri collision across scopes

A uri is built from kind, namespace and title. Two scopes that save the same title get the **same uri**. dm-lite keeps one record per (uri, scope), so they do not overwrite each other. We ran it on a tenant: Ana saved a lesson "Standup format" in `user:ana`, an operator saved the same title in the global scope.

- Ana's recall returned **only her copy**. When a reader sees several copies of one uri, recall keeps one: the copy in the reader's own write scope if it ranked, else the newest.
- The global copy was untouched and a reader without Ana's scope still got it.
- Ana's `forget` closed only her copy (`{"forgotten":1}`). The global record stayed.
- A full-tenant `forget` of that uri closes the copy in every scope.
- A scoped `link` needs one endpoint that is wholly in the writer's scope. Ana's `link` from the shared uri to a global decision was refused with `edge endpoint not found (or not visible to this identity): ...`. The refusal does not say which scope holds the uri. Edges are keyed by uri only (not by scope) in 0.5.11; scope-keyed edges (an edge that belongs to one scope) are a design kept with the maintainers, not code. Its finding: today a link refusal can reveal that another scope holds the same title, and a legitimate link to a shared uri can be refused.
- `[[name]]` references never resolve into another scope. A scoped record whose uri another scope also holds derives no `[[...]]` edge until it is the only holder again.

Practical rule: put a stable per-record id in the title when you want records to stay separate, and keep operator text in the global scope under titles users do not reuse.

## Pattern B: tenant per team

```bash
dmem admin add finance --label team-lead
dmem admin add legal   --label team-lead
```

Each team's tokens are full-tenant tokens of that tenant, or scope-bound inside it. Nothing in `finance` is visible to `legal`. There is no cross-tenant search. Shared company knowledge must be written into each tenant (a small loop over tenants with the operator's tokens).

## Mixing the two

You can use both: a tenant per department, and scopes per user inside each. Tenant count has no stated limit in the code. The capacity test ran one tenant only. To confirm: the cost of hundreds of tenants (each holds an open database and vector index while in use). `/metrics` reports `dmem_tenants_open`.

## Agents on a shared tenant

Several agents (an assistant, a reviewer) can share a tenant. Give each an agent label (`dmem admin add <tenant> --agent assistant`). Each then gets its own persona tree `agents/<name>/` and its writes are tagged. Combine with scopes if agents act for users. Remember: the agent label is not access control outside `agents/`.

Next: [Embeddings and recall](Embeddings-and-recall). A concrete design is in [Reference architecture](Reference-architecture).
