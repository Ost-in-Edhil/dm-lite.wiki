# Run as a client

**What this page is for.** It shows how to point a machine at a dmem server, one you host (see [Run as a server](Run-as-a-server)) or one someone runs for you. The CLI, the agent hooks and the MCP server all become thin clients of that server; you set the URL once and everything follows. Local versus remote is only the URL.
**Who reads it.** Anyone who connects a laptop, a build host or an agent to a shared memory.

## Local (same machine)

If you ran `dmem service install` (see [Run as a server](Run-as-a-server#run-it-as-a-managed-service)), this machine's config already points at the loopback daemon, so you are a client of your own local server. This is the one-machine setup the quickstart produces.

## Remote

```bash
dmem login https://server:8077 --ca-cert cert.pem   # --ca-cert only for a self-signed server
dmem recall "..."                                    # now served by the remote, in your tenant
dmem status                                          # shows the connection
dmem logout                                          # disconnect (back to local)
```

Give `dmem login` the token **without putting it on the command line**: set `DM_LOGIN_TOKEN` or let it prompt. A token given as an argument lands in your shell history and in `ps` output. (The line `dmem admin add` prints, `the user runs: dmem login <url> <token>`, shows the argument form; do not paste it as is.)

```bash
DM_LOGIN_TOKEN="$(cat my.tok)" dmem login https://localhost:18097 --ca-cert cert.pem
# logged in to https://localhost:18097
```

We ran this against a TLS server with a self-signed certificate (`--tls-generate`). `dmem login` writes the config file (`~/.config/dmem/config.toml`, or the path in `DM_CONFIG`) with a `[server]` block of mode 0600: `url`, `token`, and `ca_cert` when you gave one. From then on the CLI and all the agent hooks talk to the server with that token instead of local memory. `dmem setup` can do this interactively.

- **TLS is always verified.** There is no switch to skip it: `dmem login --insecure` is not an option any more (`error: unexpected argument '--insecure'`), and a config that still says `insecure = true` is refused with a recipe. For a self-signed server, give its certificate with `--ca-cert`. This **adds** that certificate as a trusted root next to the system roots; it does not pin the server to it. Use a certificate that belongs to this server alone, so it cannot vouch for other names.
- **No tokens over plain HTTP off-host.** `dmem login http://<non-loopback host>` is refused: `refusing to send the token over http:// to a non-loopback host; use an https:// url`.
- **mTLS (client certificate).** `dmem login <url> --client-cert <pem> --client-key <pem>`, or `DM_CLIENT_CERT` and `DM_CLIENT_KEY`. The key file must be mode 0600, owned by you and not a symlink. `dmem doctor` shows the certificate and its expiry. `dmem serve` itself does not request client certificates; enforcing them needs a reverse proxy ([Identity and access](Identity-and-access#transport-security)).
- **One-off calls.** `dmem --endpoint https://server:8077 recall "x"` overrides the configured server for one command. **The token and the client certificate still come from `DM_TOKEN` or the config, so they are sent to whatever URL you name.** Check the URL, and set `DM_TOKEN` for that command when it is another server's. Do not `export DM_ENDPOINT` in a shell: every later command, including hooks started from it, would send your configured token to that address. Use the `--endpoint` flag per command. `dmem --scope <scope> ...` (or `DM_WRITE_SCOPE`) names the scope of a write; `--scope ''` is a deliberate global write.

If the token carries an agent label (see [Run as a server](Run-as-a-server#per-agent-identity-tokens)), this machine acts as that agent: it is served that agent's persona plus the shared governance, and its writes carry an `author:<agent>` tag.

## What "becomes a client"

After login, everything that reads or writes memory routes to the server:

- the `dmem` CLI commands,
- the lifecycle hooks wired into your agents (persona, recall, save nudge),
- the `dmem mcp` stdio server.

The wiring of your agents does not change; only the server URL does. Two caveats:

- A prompt hook that talks to a remote server waits at most 5 seconds and injects nothing if the server does not answer.
- `dmem skills sync` and `dmem skills list` read the local store, not the server (we ran `skills list` as a remote client: `no skills imported yet`).

Next: [Wiring your agents](Wiring-your-agents), [Save, recall, and time travel](Save,-recall,-and-time-travel).
