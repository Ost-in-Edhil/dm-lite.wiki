# Tenants and users

**What this page is for.** It shows how to model different kinds of owners as tenants, and how to create, list, suspend, remove and purge tenants, issue and revoke tokens, onboard and offboard a user, and move records.
**Who reads it.** Operators who run the admin commands, and architects who choose the tenant layout.

dm-lite has two administrative objects: **tenants** and **tokens**. It has no user table. A "user" is a scope name, plus whatever token your product issues for it. All admin commands need the root admin token:

Name the server per command with `--endpoint` and do not `export DM_ENDPOINT`: both send the configured token to the URL they name.

Give the admin token to one command at a time, from a 0600 file, and do not export it into a shell that runs your application or an agent. A small shell function does it:

```bash
A() { DM_TOKEN="$(cat /etc/dmem/admin.token)" dmem --endpoint http://127.0.0.1:8077 "$@"; }     # usage: A admin list
```

The examples below write `dmem admin ...`; read it as `A admin ...`. (Tokens in command-line arguments are visible to other users of the host in `ps`. The commands here that take a token as an argument are marked; on a shared host use the HTTP forms with `curl -H @file`.)

Every command below was run against a local test server unless marked otherwise.

## Choose the model for each kind of tenant

| Kind | Layout | Tokens | Why |
|---|---|---|---|
| **Personal owner**: one person, several agents | One tenant (`me`). No scopes. | One agent-labelled full-tenant token per agent: `--agent claude`, `--agent hermes`. | One shared memory. Each agent gets its own persona under `agents/<name>/`. Writes carry `author:<agent>`. |
| **Project**: a team sharing one tenant | One tenant (`proj`). Shared records in the global scope. Per-person scope only where privacy is needed. | A full-tenant token for the lead; scope-bound tokens (`--scope-read user:sam --scope-write user:sam`) for people who need a private area; agent labels for bots. | Team knowledge is shared by default. Everyone with a full-tenant token reads everything, so share a tenant only with people and agents you trust. |
| **Organisation, option 1**: one tenant, a scope per user, a global scope | One tenant (`hub`). | Scope-bound tokens, or one adapter plus child tokens ([Multi-user patterns](Multi-user-patterns)). | One copy of shared knowledge, one backup, one place to search. |
| **Organisation, option 2**: one tenant per department | `finance`, `legal`, ... | Per tenant, as above. | Hard isolation; separate lock, database and erase cycle. |

Trade-offs between the two organisation options:

- **Lock.** One lock per tenant. In option 1 every user's request takes the same lock for its database work, so one slow request (a bulk import, a purge, a lint) delays all users. Option 2 spreads users across locks. There is no quota per user or per scope in dm-lite; the only limit is the per-token rate limit (600 a minute by default).
- **Size.** Recall time grows with the number of records in the tenant ([Sizing and limits](Sizing-and-limits)). Splitting tenants keeps each small.
- **Shared knowledge.** Option 1 holds one global copy. Option 2 needs a copy per tenant.
- **A uri can be held by several scopes.** Two scopes that save the same kind, namespace and title share one uri but keep separate rows. A reader who can see both gets one hit, preferring its own scope's copy. A scoped `link` can be refused because another scope holds the uri, and the refusal looks like a missing record. Option 2 avoids this across departments, not inside one. See [Multi-user patterns](Multi-user-patterns#uri-collision-across-scopes).
- **Erase.** Option 1 erases a person with `purge_scope`. Option 2 erases a department with `rm` then `purge_tenant`.

Tenant names are lower-cased, and every character outside `a-z`, `0-9`, `-` and `_` becomes `_` (`canonical_tenant` in `src/config.rs`). An empty name becomes `default`. Use short names from that alphabet.

## Create a tenant and the first token

```bash
dmem admin add hub --label operator
```

```
created tenant 'hub'. one-time token (save it now, shown once):
    dmem_<40 hex>
the user runs:  dmem login http://127.0.0.1:18095 <token>
```

The last line is a hint. Do not run it with the token as an argument: it lands in your shell history and in `ps`. Use `DM_LOGIN_TOKEN` or the prompt (`dmem login <url>`).

- This creates the tenant (if it is new) and a full-tenant token. The token is shown **once**. Only its hash is stored. Capture it into a 0600 file or a secret store at once.
- `--display "Human name"` stores a display name. `--label` is a free text tag for you (see below).
- Running `dmem admin add` again for an existing tenant adds another token. It does not change the old ones.

Capture a token without printing it (a pattern we used):

```bash
(umask 077; dmem admin add hub --label ana --scope-read user:ana --scope-write user:ana \
   | grep -o 'dmem_[0-9a-f]*' | head -1 > ana.tok)
(umask 077; printf 'Authorization: Bearer %s\n' "$(cat ana.tok)" > ana.hdr)   # for curl -H @ana.hdr
```

The `umask 077` makes the files owner-only from the moment they exist, and no raw file with the whole output is left. The token still sits in `ana.tok` and `ana.hdr`: move both into your secret store and delete them. Plain `rm` or `shred` does not reliably destroy a file on an SSD, a journaling or a copy-on-write filesystem; keep such files on an encrypted volume and delete the key to destroy them.

## Issue tokens

| Goal | Command |
|---|---|
| Operator token | `dmem admin add hub --label operator` |
| Agent token | `dmem admin add hub --label assistant --agent assistant` |
| User, private scope | `dmem admin add hub --label ana --scope-read user:ana --scope-write user:ana` |
| User, read-only | `dmem admin add hub --label ana-ro --scope-read user:ana` |
| User or team, no shared text | add `--no-global` (needs `--scope-read`) |
| Proxy | `dmem admin add hub --label proxy --adapter --scope-read user:ana --scope-read user:ben` |
| Same, over HTTP | `POST /admin/tenant` with `scope_read`, `scope_write`, `adapter`, `no_global`, `agent`, `label` |

Gotchas we hit:

- `--scope-read` repeats. `--scope-read user:ana,user:ben` makes one scope with a comma in its name.
- `--adapter` alone is refused: `an adapter token needs scope_read (its cap); pass adapter_uncapped for an uncapped adapter`. Do not take the hint: an uncapped adapter reaches every scope and writes global ([Identity and access](Identity-and-access)).
- `--scope-write ''` is accepted and makes a **global writer**. Never use it for a user token.
- `--no-global` with write scope `''` is refused.

## List tenants and tokens

```bash
dmem admin list
```

```
- hub                  active     6 token(s)  agents: assistant
- me                   active     2 token(s)  agents: claude,hermes
- proj                 active     2 token(s)
```

The list shows each tenant's status, its count of live tokens (child tokens included), its agent labels, and `explicit write scope` when the policy is on. The HTTP form, `GET /admin/tenants`, also lists live child tokens (parent label, scopes, `expires_ms`, an 8-hex prefix of the hash). **It does not list the tokens' labels or last-used time.** Keep your own register: user, label, scopes, date minted. (To confirm: `last_used_ms` is stamped at most once a minute per token, per CHANGELOG 0.5.9, but no command shows it in 0.5.11.)

The label you pass at mint time is stored, and child tokens inherit `child:<parent label>`. The admin list does not print it. Put the label in your register too.

## Revoke and rotate

```bash
# one token: the value goes in a body file, never in argv (we ran this)
case "$(cat ana.tok)" in dmem_*) ;; *) echo "token file empty or wrong"; exit 1 ;; esac
(umask 077; printf '{"target":"%s"}' "$(cat ana.tok)" > rev.json)
curl -s -X POST $BASE/admin/revoke -H @admin.hdr -H 'Content-Type: application/json' -d @rev.json
# {"revoked":1}

dmem admin revoke hub                  # revoke EVERY token of the tenant (a name, not a secret)
```

**Why the body file:** `dmem admin revoke <token>` puts the token in the command line, where any user of the host sees it in `ps`. Also, `dmem admin revoke ""` is read as a tenant name and revokes every token of the tenant `default`, so check the file first, as above.

```
revoked 1 token(s)
revoked 6 token(s)
```

- A revoke takes effect on the next request (the server reads `iam.db` on every request).
- Revoking a token also removes its child tokens. A child can also be revoked by its own value.
- You need the token's value (or the tenant name). If you lost the value, you can revoke only the whole tenant. Keep a register that can find the value (in a secret store).
- **Static tokens from `DM_TOKEN_<TENANT>` environment variables are not revoked by `dmem admin revoke <tenant>`.** If the tenant also has IAM tokens, the revoke succeeds for those, prints no warning, and the env token keeps working (we ran it: `revoked 1 token(s)`, and a request with the env token still answered 200). If the tenant has no IAM token, the answer is `tenant '...' is served from DM_TOKEN_* env vars, not IAM: remove those and restart`. To cut an env token: remove the `DM_TOKEN_<TENANT>` variable (and `DM_TOKEN_<TENANT>__<AGENT>`) from the server environment and restart. To cut it at once without a restart, suspend the tenant with `dmem admin rm <tenant>`: an env token of a suspended tenant gets 401 (we ran it).

**Rotate a token** (there is no rotate command):

1. Mint a new token with the same flags: `dmem admin add hub --label ana-2 --scope-read user:ana --scope-write user:ana`.
2. Give it to the user or store it where the proxy reads it.
3. Revoke the old one with the body-file form above.

We ran this: after step 3 the old token got 401 and the new one read the same scope. Rotate the root admin token by changing `DM_ADMIN_TOKEN` and restarting.

## Suspend, remove and purge a tenant

| Step | Command | Effect |
|---|---|---|
| Suspend | `dmem admin rm hub` | Status `suspended`. All tokens (also env tokens of that tenant) stop working. The database stays. Output: `removed tenant hub`. |
| Re-activate | `dmem admin add hub` | **Minting any token for a suspended tenant (also a scoped one, `dmem admin add <tenant> --scope-read ...`) makes it active again, with its data, and the `DM_TOKEN_<TENANT>` env tokens work again too.** We ran the first part. |
| Erase | `dmem admin purge_tenant hub` | Only for a suspended tenant (an active one gets 409). Deletes the database, the vector index and the tokens. Output: `erased tenant hub`. Status `purged`. |

After a purge the name still exists in the list as `purged`. **`dmem admin add` on a purged tenant creates a new, empty tenant under the same name** (we ran it; the old database was gone). `dmem admin rm` on a name IAM does not know answers 400 `tenant 'x' is not in IAM; if it is served from DM_TOKEN_* env vars, remove those and restart`.

## The explicit-write-scope policy

Set it on every tenant where full-tenant tokens write for several users:

```bash
dmem admin policy hub                                           # read
dmem admin policy hub --require-explicit-write-scope true       # set
```

After that a full-tenant write must say where it goes: `dmem --scope user:ana remember "..."` or `X-DM-Write-Scope`. `--scope ''` is a deliberate global write. Scope-bound tokens and adapters are unaffected. Turn it on only after every client that writes with a full-tenant token names its scope. Details in [Identity and access](Identity-and-access).

## Onboard a user

1. Choose the scope name: `user:<stable id>`.
2. Add the scope to the proxy's cap. A cap is fixed at mint time, so mint a new capped adapter with the full scope list, deploy it, then revoke the old one. Revoking the old adapter signs out every user's child tokens, so batch joiners and leavers into one re-mint. Never use an uncapped adapter for this. If you use per-user tokens instead, mint one (`--scope-read user:ana --scope-write user:ana`).
3. Record user, token label, scopes and date in your register. Store the token in a secret store, not in an application table or its backups.
4. Seed the user's scope if needed: an operator can write for a scope with `dmem --scope user:ana remember "..."`.
5. Test as the user: a write lands in the scope (`{"scope":"user:ana",...}`), a read of global knowledge works, a read of another user's scope returns `[]`.

## Offboard a user

A scope can be reached by more than one token: the user's own token, child tokens minted from the adapter (valid up to 24 hours), bots scoped to the user, and the adapter's cap. If you purge first, those tokens can write new records into the scope afterwards. We ran it: after `purge_scope`, a still-valid child token saved a new note into the purged scope, and a second `purge_scope` erased it. So the order is:

1. **Stop every writer that can name the scope.** Revoke: the user's own token and their bots; the adapter that has the scope in its cap (revoking an adapter also kills **all** its child tokens, for every user); **any full-tenant or agent-labelled token**, which can write into any scope with `X-DM-Write-Scope`, unless you can show it is not used for this; **`DM_TOKEN_*` env tokens** (remove the variable and restart, or suspend the tenant with `dmem admin rm`); and **any uncapped adapter**. Whoever you cannot revoke, you must stop in another way, or the purge can be undone by a later write. Re-minting the adapter signs out every user's child tokens at once (children end with their parent), so **batch changes**: offboard several users, and add the newcomers, in one re-mint. To avoid an outage, mint a replacement adapter without this scope first (`dmem admin add hub --label proxy-2 --adapter --scope-read user:cy ...`), deploy it, then revoke the old one. Revoked tokens get 401 on the next request.
2. **Export what must be kept**, if anything (see "Move records"). Do it before the purge.
3. **Purge the scope.** `dmem admin purge_scope hub user:ben`. We got `erased 1 record (1 version) of scope user:ben in hub`. This removes every version of the user's records, their search entries, vectors and edges.
4. **Purge again until it says `erased 0`.** In our run the final output was `erased 0 records (0 versions) of scope user:ben in hub`. Then run a recall with an operator token for a phrase from the user's notes and expect `[]`. Remove the user from your product and your register.

**What stays behind, and why:**

- **Global-scope records the user wrote** (if they were an operator or wrote with `--scope ''`, or held a global-writer token). A scope purge never touches the global scope (`400 scope: the global scope cannot be purged by scope`). `forget` is **not** erasure: it keeps every version. To erase them, use `POST /admin/purge` (or `dmem purge`) by namespace, but **a namespace purge erases that namespace in every scope**, including other users' records under the same shared namespace (for example `resources/notes`). Purge only a namespace that holds nothing but the leaver's records, or accept the loss of the others, or re-save what must be kept first.
- **Records in the global scope that mention the user.** They are shared knowledge, not the user's scope.
- **Backups and snapshots.** A purge does not reach them, and a restore revives purged data. Keep a replay log ([Administration](Administration)).
- **Records in other scopes that cite the user's uris**, such as an edge. Edges that point to an erased record are removed with it; text copied by another person stays, because it belongs to that person's scope.
- **The server log.** dm-lite writes no per-user audit log, but error lines can quote record uris, whose slugs come from titles and first words. Also outside dm-lite: harness transcripts, the hook debug log, `dmem-pre-edit-*.seen` files, synced skills and the model provider's copies ([Administration](Administration)).

## Move records

dm-lite has no export route and no copy-between-tenants command. What exists:

- **Between scopes, in a tenant.** Read the record (`/history` or `/recall`), then save it again under the new scope with a full-tenant token and the header `X-DM-Write-Scope: <new scope>` using `POST /import` with the original `created_ms`. Then `forget` the old one, or purge it if it must not remain in history (the old scope's history keeps the text until purged). We ran this: the moved record kept `created_ms` 1797000000000 and landed in `user:carol2`; the old copy was closed with `{"forgotten":1}` and stays in history until purged. The uri stays the same when kind, namespace and title stay the same.
- **Between tenants.** The same, with the target tenant's operator token. You write the loop yourself: list the records with `/recent`, `/recall` or a namespace-scoped recall, then `/import` each. There is no bulk export (to confirm: a full-store listing route; none is in the route table).
- **From a v1 export.** `dmem migrate --file export.jsonl` (or `--url` and `--token` to pull `GET /admin/export` from the old server; the `--token` argument shows in `ps`, so instead fetch the export with `curl -H @old.hdr` into a 0600 file and use `--file`, or pipe it to `--file -`, which we ran with one line). It keeps the original creation time. With `--scope <s>` the records land in that scope. We ran it with one line: `{"record_type":"memory","title":"Legacy fact","body":"...","created_at":"2025-03-01T10:00:00Z"}` and got `migrated 1 records, skipped 0`; the record carried `created_ms` 1740823200000 in scope `user:legacy`. Field names are read loosely (`record_type`, `kind`, `type`; `title`, `name`; `body`, `text`, `content`; `created_at`, `created_ms`), so test a sample first (to confirm for your export).
- **From files.** `dmem import <dir>` loads markdown files with a small header (`kind`, `namespace`, `title`).

Restricted tokens cannot backdate: `created_ms` and a higher `importance` are refused for scope-bound and adapter tokens.

## Checklists

**Onboarding**

- [ ] Scope name chosen, no clash with an existing scope.
- [ ] Token minted with the right scopes, `--no-global` if it must not see shared text.
- [ ] Token in the secret store; entry in the register.
- [ ] Explicit-write-scope policy on, if operators also write.
- [ ] First write and first read tested as the user; foreign scope returns nothing.

**Offboarding**

- [ ] Every token that reaches the scope revoked: the user's, their bots, the adapter (new adapter minted without the scope first), children with it.
- [ ] Anything to keep exported or moved.
- [ ] `purge_scope` run, then run again until it says `erased 0`.
- [ ] Global-scope records by the user reviewed (`forget` is not erasure; a namespace purge hits every scope).
- [ ] Revoke and purge written to the replay log.
- [ ] Backup retention and outside copies (transcripts, logs) for the user's data decided and recorded.
- [ ] Register updated.

**Retiring a tenant**

- [ ] `dmem admin rm <tenant>`; wait for the retention period.
- [ ] `dmem admin purge_tenant <tenant>`.
- [ ] Backups of that tenant removed or expired.

Next: [Sizing and limits](Sizing-and-limits).
