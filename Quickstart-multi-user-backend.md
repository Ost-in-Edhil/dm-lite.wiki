# Quickstart: dm-lite behind a SaaS backend

**What this page is for.** It walks from an empty machine to a backend that gives each signed-in user a private memory plus shared company knowledge, with isolation checked. It takes about 30 minutes.
**Who reads it.** The engineer who builds the first integration. Read [Architecture](Architecture) first.

Every command below was run on a local server. Tokens are kept in files with mode 0600 and never printed here. `$BASE` is the server address (we used `http://127.0.0.1:18095`).

## 1. Start a server

```bash
umask 077                                    # every file below is owner-only from creation
mkdir -p /srv/dmem/data
head -c 24 /dev/urandom | od -An -tx1 | tr -d ' \n' > /srv/dmem/admin.token

DM_CONFIG=/dev/null \
DM_DATA_DIR=/srv/dmem/data \
DM_ADMIN_TOKEN="$(cat /srv/dmem/admin.token)" \
  dmem serve --addr 127.0.0.1:8077
```

- `DM_CONFIG=/dev/null` ignores any config file.
- For tests without the model add `DM_REQUIRE_MODEL=0`. Recall then matches by words only. On our test host the model was cached, so the examples used the real model either way.
- **Set `DM_ADMIN_TOKEN` before the first start.** Without it the server prints a generated root admin token to stderr and keeps it valid ([Administration](Administration)).
- Check it: `curl -s $BASE/readyz` returns `{"checks":{...},"status":"ready"}`.
- For a real deployment add TLS (`--tls-cert`, `--tls-key`) and a service unit. A reverse proxy runs on the same host and talks to `127.0.0.1`; that is safe only on a host with no other users or untrusted processes, since any local user can reach the dmem port directly. Do not use `--allow-insecure-http` off the host.

In a second terminal:

```bash
A() { DM_TOKEN="$(cat /srv/dmem/admin.token)" dmem --endpoint http://127.0.0.1:8077 "$@"; }   # token and URL reach one command at a time; do not export DM_ENDPOINT
```

## 2. Create the tenant and the tokens

```bash
umask 077
# operator: full-tenant, writes shared knowledge and rules
A admin add qs --label operator | grep -o 'dmem_[0-9a-f]*' | head -1 > operator.tok
# proxy: a CAPPED adapter, listing the scopes it may serve (repeat --scope-read)
A admin add qs --label proxy --adapter --scope-read user:ana --scope-read user:ben \
  | grep -o 'dmem_[0-9a-f]*' | head -1 > proxy.tok
# every full-tenant write must name its scope
A admin policy qs --require-explicit-write-scope true
# header files for curl, so no token appears in a command line
for n in operator proxy; do printf 'Authorization: Bearer %s\n' "$(cat $n.tok)" > $n.hdr; done
```

- `umask 077` makes the files owner-only before they are written, and the token never lands in a raw output file. The tokens stay in `operator.tok`, `proxy.tok` and the `.hdr` files: move them to your secret store and delete them (see the shred caveat in step 8).
- The adapter is **capped**. When a person joins, mint a new adapter with the longer list, deploy it, and revoke the old one. Do not use `--adapter-uncapped`: it reads any scope and writes global.
- Curl reads `Authorization: Bearer ...` from the header file with `-H @file`. A token given with `-H "Authorization: Bearer $TOKEN"` appears in `ps` for every user of the host.

## 3. Load shared knowledge and rules (operator)

```bash
curl -s -X POST $BASE/remember -H @operator.hdr \
  -H 'Content-Type: application/json' -H 'X-DM-Write-Scope;' \
  -d '{"text":"Leave policy: staff get 14 days of annual leave; apply through the HR portal.","namespace":"resources/policies"}'
# {"scope":"","uri":"daimon://resources/policies/memory/leave-policy-staff-get-14-days-of-annual-leave-apply-through"}
```

`X-DM-Write-Scope;` sends an empty header: a deliberate global write. Without it, the policy refuses the write with `this tenant requires an explicit write scope`.

Persona, protocols and the SOP index go in the same way with `POST /import` or `dmem --scope '' import <file.md>` (see [Governance](Governance)).

## 4. Write the backend client

This is the whole proxy role in Python (standard library only). The user id comes from your session, never from user input:

```python
# memory_client.py
import json, os, re, urllib.request

BASE = os.environ["DMEM_BASE"]
TOKEN = open(os.environ["DMEM_ADAPTER_TOKEN_FILE"]).read().strip()

def _post(path, body, scope=None, write=False):
    headers = {"Authorization": "Bearer " + TOKEN, "Content-Type": "application/json"}
    if scope:
        headers["X-DM-Scopes"] = scope
        if write:
            headers["X-DM-Write-Scope"] = scope
    req = urllib.request.Request(BASE + path, json.dumps(body).encode(), headers)
    try:
        with urllib.request.urlopen(req) as r:
            return json.load(r)
    except urllib.error.HTTPError as e:
        return {"http": e.code, "error": json.load(e).get("error")}

def _scope(user_id):
    # X-DM-Scopes is split on commas: an id with a comma would name extra scopes.
    if not re.fullmatch(r"[A-Za-z0-9_-]+", str(user_id)):
        raise ValueError("invalid user id")
    return f"user:{user_id}"

def recall(user_id, query, limit=5):
    return _post("/recall", {"query": query, "limit": limit}, _scope(user_id))

def remember(user_id, text):
    return _post("/remember", {"text": text}, _scope(user_id), write=True)

def session_token(user_id, ttl_secs=3600):
    # a child token of the adapter, for a client-side agent
    s = _scope(user_id)
    return _post("/token/child", {"ttl_secs": ttl_secs, "scope_read": [s], "scope_write": s})
```

## 5. Check isolation

```python
# demo.py
import memory_client as m
print(m.remember("ana", "Ana prefers meetings after 10am."))
print(m.remember("ben", "Ben is allergic to peanuts."))
print([r["title"] for r in m.recall("ana", "meeting preferences")])
print([r["title"] for r in m.recall("ben", "meeting preferences")])
print([r["title"] for r in m.recall("ana", "how many days of annual leave", limit=2)])
print(m.remember("zed", "Zed is not in the cap."))
print("token" in m.session_token("ana"))
```

```bash
DMEM_BASE=$BASE DMEM_ADAPTER_TOKEN_FILE=proxy.tok python3 demo.py
```

Output of our run:

```
{'scope': 'user:ana', 'uri': 'daimon://resources/notes/memory/ana-prefers-meetings-after-10am'}
{'scope': 'user:ben', 'uri': 'daimon://resources/notes/memory/ben-is-allergic-to-peanuts'}
['Ana prefers meetings after 10am.']
[]
['Leave policy: staff get 14 days of annual leave; apply through the HR portal.']
{'http': 400, 'error': "write scope 'user:zed' is outside this adapter token's scope cap"}
True
```

Read it line by line:

1. Ana's note is stamped `user:ana`; Ben's `user:ben`.
2. Ana finds her own note. Ben asking the same question gets nothing: he cannot see Ana's scope.
3. Ana also reads the shared leave policy from the global scope.
4. A user outside the adapter's cap cannot be written. The server refuses.
5. The proxy can mint a child token for a session.

If the second list is not empty in your system, stop: your proxy is sending the wrong scope. Also test an id such as `ana,user:ben`: the client raises `ValueError` before any request is made.

## 6. Connect the model

Do not give the model a token. Expose two tools in your backend, `recall(query)` and `remember(text)`, that call `memory_client` with the signed-in user's id. Put the persona and protocols in the model's instructions in one of two ways:

- from dm-lite: `POST /mcp` with `initialize` returns them in `instructions` for the token you use (up to 5 persona and 5 protocol records), or `POST /persona` returns them as records;
- from your own prompt, loaded once from `POST /persona`.

Choose one place. See "Hooks: best practice" in [Governance](Governance#hooks-best-practice).

## 7. Operate it

| Task | Command |
|---|---|
| Is it healthy? | `curl -s $BASE/readyz`, and `curl -s $BASE/metrics -H @metrics.hdr` with a scrape-only token (`DM_METRICS_TOKEN`, at least 16 characters, set in the server environment), not the admin token. We saw `dmem_ready 1`. |
| Rate limit | Default 600 requests a minute per token. One adapter serving all users shares it: raise `DM_RATE_PER_MIN`. |
| Backup | `(umask 077; sqlite3 data/iam.db ".backup 'bk/iam.db'")` and the same for each `data/tenants/<t>.db`, into a 0700 directory, encrypted before it leaves the host. Keep a replay log of revokes and purges and apply it after any restore ([Administration](Administration)). |
| Hygiene | `DM_TOKEN="$(cat operator.tok)" dmem --scope '' lint` (the policy tenant needs the scope) |
| Offboard a user | Stop every writer that can name the scope first: the user's own token, bots, full-tenant and agent-labelled tokens, `DM_TOKEN_*` env tokens and any uncapped adapter (mint a new adapter without the scope, deploy it, revoke the old one: that also ends every child token), then `A admin purge_scope qs user:ben`, then run it again until it prints `erased 0`. Full order and the reasons: [Tenants and users](Tenants-and-users). |
| Rotate the adapter | Mint a new adapter, deploy it, revoke the old one with the `-d @rev.json` form ([Tenants and users](Tenants-and-users#revoke-and-rotate)) |

## 8. Clean up the test

```bash
rm -f operator.tok proxy.tok operator.hdr proxy.hdr      # then the admin token file
# stop the server with SIGTERM: it flushes and exits 0
```

`rm` and `shred` do not reliably destroy a file on an SSD, a journaling or a copy-on-write filesystem. Keep token files on an encrypted volume (or in tmpfs) and destroy the key, or keep tokens only in a secret store from the start. In production, rotate every token that was ever written to an unencrypted disk.

## Where to go next

- Choose the data model: [Multi-user patterns](Multi-user-patterns).
- Review the token rules before production: [Identity and access](Identity-and-access).
- Plan capacity and backups: [Sizing and limits](Sizing-and-limits).
- Design the rules your agents follow: [Governance](Governance).

Next: [Reference architecture](Reference-architecture) for the design behind this client, [Administration](Administration) for running it.
