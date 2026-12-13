# Migrate, upgrade, and build from source

**What this page is for.** It shows how to bring data in from an older system, keep dmem current with a signed upgrade, and build it yourself.
**Who reads it.** Operators and maintainers.

## Migrate in

```bash
# from daimon-memory v1 (a JSONL export), keeping original timestamps. Preferred: the token stays in a header file, not in argv:
curl -s -H @old.hdr https://v1-host:8080/admin/export | dmem migrate --file -
dmem migrate --file export.jsonl          # an export you already saved

# last resort: let dmem pull it (the --token value is visible in ps on a shared host):
dmem migrate --url https://v1-host:8080 --token <admin-token> [--ca-cert <pem>]

# from a folder of markdown (for example an Obsidian vault):
dmem import ~/vault/                       # folder -> namespace, "# H1" or filename -> title
```

`migrate` carries each v1 record across one to one (dm-lite's kinds match v1's) and keeps its original creation time (as valid time) and importance. The server's TLS certificate is always verified; for a self-signed old server pass `--ca-cert <pem>`, which adds that certificate as a trusted root (there is no `--insecure`). Fetching with `curl -H @old.hdr` and piping to `--file -` keeps the old server's admin token out of `ps` (we ran `--file -` with one line; the `GET /admin/export` call itself was not run, there is no v1 server here). With a scope (`dmem --scope user:legacy migrate --file export.jsonl`) the records land in that scope. We ran it: `{"record_type":"memory","title":"Legacy fact","body":"...","created_at":"2025-03-01T10:00:00Z"}` gave `migrated 1 records, skipped 0` with the original date. Field names are read loosely (`record_type`, `kind`, `type`; `title`, `name`; `body`, `text`, `content`; `created_at`, `created_ms`), so test a sample of your export first.

`import` walks a folder of `.md` files, uses a frontmatter header (`kind`, `namespace`, `title`) when present and infers the rest, and skips files unchanged since the last import (`--force` re-imports). Importing `persona` or `protocol` records needs an operator token ([Governance](Governance#who-may-write-governance-records)).

There is no export command and no copy between tenants; moving records is in [Tenants and users](Tenants-and-users#move-records).

## Keep it updated

```bash
dmem upgrade           # latest stable release
dmem upgrade --pre     # include release candidates (rc, beta)
```

`dmem upgrade` finds the newest release on GitHub Releases, downloads the archive and its detached `.minisig` signature, verifies the signature against a release key compiled into your binary, asks for confirmation (`--yes` skips only the question), then replaces the binary and the native vector library. An unsigned or tampered archive never leaves the temporary directory. `--pre` includes pre-releases. We ran it on a copy of 0.5.11 and it answered `dmem 0.5.11 is already up to date (latest stable: X)` and changed nothing. **We did not run the replace path** (it replaces the binary).

Rules:

- A **managed install** does not self-upgrade. If the file `.daimon-managed` sits beside the real `dmem` binary, or `DM_MANAGED` is `1`, `true`, `yes` or `on`, `dmem upgrade` refuses before it does anything, names the installer's command and exits 3. See [Managed installs](#managed-installs) below.
- A release key was replaced in 0.3.6: an install on 0.3.5 or older must be installed by hand once.
- Roll the **server first, then the clients**. A newer client may refuse features an older server lacks (`--scope` against a server older than 0.3.7).
- Stop with SIGTERM, replace the binary and the library together, start. Restarting is not hot: requests during the restart fail.
- First start of 0.5.11 derives `[[name]]` link edges for existing records, once, and logs the count. 0.5.9 added `child_tokens`; 0.5.11 added tables `refs`, `derived_edges`, `derived_state`, `supersedes`. An older binary ignores them, so a downgrade is possible but loses their effect (children refused, supersession not applied). **Revoke `no_global` tokens before a rollback to a version older than 0.5.9**: an older binary ignores the flag and reads the global scope again (CHANGELOG 0.5.9).
- Take a backup before an upgrade. There is no rollback command: restore the old binary and the backup.

## Managed installs

A host installer (for example the daimon Expert installer) owns the version set it installs and can roll it back. `dmem upgrade` knows nothing about that set, so on a managed install it refuses, names the installer's own command and exits with status 3 (any other failure of `dmem upgrade` exits 1). `--yes` and `--pre` do not get past it. It stops before it contacts any server or writes any file.

What marks an install as managed (either is enough):

1. **A marker file `.daimon-managed` beside the real `dmem` binary** (after every symlink is resolved). It can be empty; a symlink or a directory of that name counts too. The installer writes it root-owned into a root-owned directory, so nobody who cannot write there can remove it. **This is the fence that holds.**
2. **`DM_MANAGED` set to `1`, `true`, `yes` or `on`** in the command's environment (any case). It reaches only the command it is set for, so it is a convenience, not the fence.

The fence fails closed: when the program's own path cannot be resolved, or the marker lookup fails with anything but "not found", `dmem upgrade` refuses and says what failed. It does not stop someone who can write the install directory, and it does not change the signature check. It exists only in a build with `dmem upgrade` (the `dist` build has it), and it does not touch `dmem serve` or `dmem service`.

## Build from source

```bash
cargo build --release                            # pure Rust, keyword recall, no models
cargo build --release --features zvec,candle     # add the dense vector store plus bge-small semantics
cargo build --release --features dist            # the full release binary (all of the below)
```

The default build is offline and light. Features:

| Feature | Adds |
|---|---|
| `zvec` | The dense vector store (downloads or builds a native library). |
| `candle` | Real bge-small embeddings (downloads the model once on first use); the release embedder, overridable to a multilingual checkpoint by environment ([Embeddings and recall](Embeddings-and-recall)). Implies `zvec`. |
| `fastembed` | An alternative embedder on ONNX. Implies `zvec`. |
| `model2vec` | Small static embeddings. Implies `zvec`. |
| `server` | The HTTP API with built-in TLS (`dmem serve`). |
| `client` | Remote-client mode (`dmem login`, `dmem admin`). |
| `wizard` | `dmem setup`. |
| `self-update` | `dmem upgrade`. |
| `ui` | The graph viewer (`dmem ui`): unauthenticated, loopback, and on a logged-in client it shows the remote tenant ([Browse the graph](Links-supersession-and-lint#browse-the-graph)). |
| `dist` | `zvec`, `candle`, `server`, `wizard`, `self-update`, `client` and `ui`: what the release binaries ship. |

Next: [Administration](Administration), [Run as a server](Run-as-a-server).
