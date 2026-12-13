# Run as a server

**What this page is for.** It shows how to host dm-lite on a machine (a VPS, a homelab box or a cloud instance) so your machines, your agents and your team share one memory. The same binary serves many tenants over HTTP(S), one bearer token per tenant.
**Who reads it.** Operators who start and expose `dmem serve`. Day-to-day running (health, backup, erasure) is in [Administration](Administration). Connecting from a machine is in [Run as a client](Run-as-a-client).

## Start it

Unpack the release archive. Keep `dmem` and the native vector library (`libzvec_c_api.so` on Linux) in the same directory.

```bash
umask 077
export DM_DATA_DIR=/srv/dmem/data                      # tenants, vectors and iam.db live here
export DM_ADMIN_TOKEN="$(cat /etc/dmem/admin.token)"   # at least 16 characters; set it BEFORE the first start
dmem serve --addr 127.0.0.1:8077                                          # plain HTTP, loopback only (it warns)
dmem serve --addr 0.0.0.0:8077 --tls-generate --tls-san memory.example.com   # self-signed certificate under <data>/tls/
dmem serve --addr 0.0.0.0:8077 --tls-cert cert.pem --tls-key key.pem         # your own certificate
```

**Set `DM_ADMIN_TOKEN` before the first start.** On a fresh data directory without it, the server generates a root admin token, prints it to stderr (so into your service log) and writes it to `admin.token` in the data directory. That token stays valid after you set `DM_ADMIN_TOKEN` later: the server only warns and names the file. If this happened, revoke it, delete the file, and scrub the log. Revoke without putting the token in argv: write `{"target":"<token>"}` to a 0600 file and send it with the `curl -X POST $BASE/admin/revoke -H @admin.hdr -d @rev.json` form in [Tenants and users](Tenants-and-users#revoke-and-rotate) (a token given to `dmem admin revoke` is visible in `ps`). **Rotate the admin token if it ever appeared in a log, a shell history or a chat.**

`dmem serve` refuses plain HTTP on a non-loopback address (we ran `--addr 0.0.0.0:18096` without TLS: `refusing to serve plain HTTP on non-loopback ... add --tls-cert/--tls-key or --tls-generate, or override explicitly with --allow-insecure-http`). **Do not use `--allow-insecure-http` off the host**: bearer tokens and memory text would cross the network in clear text.

Check it:

```bash
curl -s http://127.0.0.1:8077/healthz          # {"status":"ok"}
curl -s http://127.0.0.1:8077/readyz           # {"checks":{...},"status":"ready"}
```

With self-signed TLS, give the certificate to the client (`curl --cacert <data>/tls/cert.pem`, `dmem login <url> --ca-cert <cert.pem>`). `--ca-cert` adds that certificate as a trusted root; it does not pin the server to it. We ran this with `--tls-generate --tls-san localhost`: `curl --cacert data/tls/cert.pem https://localhost:<port>/healthz` answered `{"status":"ok"}`, and without `--cacert` curl failed. The certificate you bring must not itself be a CA and must name the host or IP in a subjectAltName (the common name alone is not read).

## Choices that matter

| Topic | What to do |
|---|---|
| Admin token | `DM_ADMIN_TOKEN`, at least 16 characters (shorter makes the server refuse to start). To rotate, set a new value and restart: the old value is revoked. A revoked value stays revoked unless `DM_ADMIN_TOKEN_ALLOW_ROTATE_BACK=1` is set (it never revives a value an operator revoked). |
| Data directory | `DM_DATA_DIR`, or `data_dir` in the config file, else the platform default. **Use a private directory** (mode 0700, owned by the service user). The server sets umask 077 for the files it creates from then on, and creates the `.db` files with mode 0600; the umask does not change files that already exist, restored or copied files keep their modes, and it does not protect a directory you made world-readable. Check with `ls -l` after a restore (`chmod -R go-rwx <data dir>` aligns old files). |
| Config file | `DM_CONFIG` names it; `DM_CONFIG=/dev/null` means none. |
| IAM failure | An unopenable `iam.db` stops the server (revocation could not be enforced). `--allow-env-only` overrides this: do not use it in production. |
| Stop | SIGTERM or SIGINT: no new connections, in-flight requests finish for up to `DM_SHUTDOWN_GRACE_SECS` (default 15), then every tenant is flushed and closed. Give your service manager a stop timeout of the grace plus 10 seconds. |
| Limits | 512 KiB body; 600 requests a minute per token (`DM_RATE_PER_MIN`, `--rate-per-min`); 60 s request timeout (`DM_REQUEST_TIMEOUT_SECS`). All in [Identity and access](Identity-and-access#rate-limit-and-timeouts). |
| Reverse proxy | Put it on the same host and talk to `127.0.0.1`, or give dmem its own TLS and firewall the port to the proxy. Details and the single-user-host caveat: [Identity and access](Identity-and-access#transport-security). |

## Tenants and tokens

Each tenant gets its own database file and vector index. The admin creates tenants and issues one-time tokens:

```bash
A() { DM_TOKEN="$(cat /etc/dmem/admin.token)" dmem --endpoint https://memory.example.com:8077 "$@"; }   # the admin token and the URL reach one command at a time
A admin add acme --label laptop        # creates the tenant and prints a one-time member token
A admin list
```

Do not `export DM_ENDPOINT` in your shell: `--endpoint` and `DM_ENDPOINT` send the configured token and client certificate to the URL named, for every command that follows. Name the URL per command, as above. The token is shown **once**; only its hash is stored. There are no passwords. A lost token is revoked and reissued. The full lifecycle (scoped tokens, adapters, rotation, offboarding, purge) is in [Tenants and users](Tenants-and-users); the token types are in [Identity and access](Identity-and-access). `DM_TOKEN_<TENANT>=<secret>` environment variables also work as a quick static full-tenant token, but `dmem admin revoke` cannot remove them (remove the variable and restart, or suspend the tenant with `dmem admin rm`).

### Per-agent identity tokens

Several agents can share one tenant's memory while each keeps its own identity: a token can carry an agent label.

```bash
dmem admin add acme --agent izu       # a member token that identifies as agent "izu"
export DM_TOKEN_ACME__IZU=<secret>    # env form; the double underscore splits tenant from agent
```

Single underscores stay part of the tenant name, and `DM_TOKEN_ACME` is the agent-less form. The server fails at start if one secret maps to two identities. An agent-labelled token changes two things: the caller is served the shared governance plus its own `agents/<agent>/` persona, never another agent's ([Governance](Governance)); and its writes carry an `author:<agent>` tag. The label is not an access list: see [Identity and access](Identity-and-access).

## Run it as a managed service

`dmem service` runs `dmem serve` as a login service (launchd on macOS, systemd `--user` on Linux). It starts on login; stopping it frees the model's memory.

```bash
dmem service install     # write the unit and the [server] block, then start it (default --addr 127.0.0.1:8077)
dmem service status
dmem service stop
dmem service start
dmem service restart
dmem service uninstall
```

`install` also points this machine's config at the daemon, so the CLI and the agent hooks become thin clients of the running process (server and client on one box).

**Set `DM_ADMIN_TOKEN` for the service first.** The unit that `dmem service install` writes does not carry a `DM_ADMIN_TOKEN` (`src/service.rs`). On a fresh data directory the daemon therefore generates a bootstrap admin token and prints it to its stderr, which is the service log or the journal, and keeps it valid. Either add `DM_ADMIN_TOKEN` (from a 0600 file) to the unit before the first start, or afterwards revoke the bootstrap token (with the `curl -X POST $BASE/admin/revoke -H @admin.hdr -d @rev.json` form in [Tenants and users](Tenants-and-users#revoke-and-rotate)), delete `admin.token` in the data directory, and clear that part of the log or journal. We did not run `dmem service` for these pages (it writes a service unit); the sub-commands are from `dmem service --help`. For a server host, write your own unit instead, and give it the environment variables above.

## The API

The routes mirror the local tools: recall, save, history, links, lint, purge, import and the admin routes, plus an open `GET /healthz` and `GET /readyz`, and `POST /mcp` for MCP over HTTP. The full list, with bodies and examples, is in [API reference](API-reference).

Next: [Administration](Administration) (health, backup, erasure), [Tenants and users](Tenants-and-users), [Run as a client](Run-as-a-client).
