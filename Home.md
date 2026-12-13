# dm-lite

**What this page is for.** It is the front door of the wiki: what dm-lite is, who should read which page, and a table of every page by task.
**Who reads it.** Everyone, first.

Memory for Hermes, Codex, Claude Code, Claude Cowork, OpenCode, Devin, Grok CLI, Claude Desktop, WorkBuddy and any MCP agent. dm-lite is daimon-memory v2: one small typed memory engine in a single binary (`dmem`). Hybrid recall (keyword and dense vector), bitemporal history, and multitenant storage (one database per tenant). These pages describe **dm-lite 0.5.11**.

The project README is the quickstart front door. This wiki is the detailed reference and the integrator and operator guide.

## Who reads what

- **I want memory for my own agents** (one person, one or more agents): [Install and first run](Install-and-first-run), then [Wiring your agents](Wiring-your-agents) and [Save, recall, and time travel](Save,-recall,-and-time-travel).
- **I run a server for a team:** [Run as a server](Run-as-a-server), [Administration](Administration), [Tenants and users](Tenants-and-users).
- **I build a product on dm-lite** (for example an internal workspace for about 300 staff, with an AI assistant): [Architecture](Architecture), [Identity and access](Identity-and-access), [Multi-user patterns](Multi-user-patterns), then [Reference architecture](Reference-architecture) and [Quickstart: multi-user backend](Quickstart-multi-user-backend).
- **I write the rules my agents follow** (support, sales, engineering, HR helpdesk): [Governance](Governance), then [Links, supersession and lint](Links-supersession-and-lint).

## All pages, by task

| I want to... | Page |
|---|---|
| Install dmem and run the wizard | [Install and first run](Install-and-first-run) |
| Wire Claude Code, Codex, Hermes, OpenCode, Devin, Grok, Desktop, Cowork, WorkBuddy | [Wiring your agents](Wiring-your-agents) |
| Save, recall, retract, ask what was true or known at a past time | [Save, recall, and time travel](Save,-recall,-and-time-travel) |
| Link records, supersede an old record, find stale rules with `dmem lint` | [Links, supersession and lint](Links-supersession-and-lint) |
| Host a server, set TLS and the admin token | [Run as a server](Run-as-a-server) |
| Connect a machine to a server | [Run as a client](Run-as-a-client) |
| Check health, read metrics and logs, back up and restore, erase data | [Administration](Administration) |
| Create tenants, issue and revoke tokens, onboard and offboard users | [Tenants and users](Tenants-and-users) |
| Upgrade (signed), migrate in, build from source | [Migrate, upgrade, and build from source](Migrate,-upgrade,-and-build-from-source) |
| Understand the parts: tenant, scope, record, recall | [Architecture](Architecture) |
| Know what each token type can read and write | [Identity and access](Identity-and-access) |
| Choose one tenant with a scope per user, or a tenant per team | [Multi-user patterns](Multi-user-patterns) |
| Pick and run the embedding model, offline, and know what a change costs | [Embeddings and recall](Embeddings-and-recall) |
| Steer agent behaviour: persona, protocols, SOPs, skills, hooks | [Governance](Governance) |
| Call a route or an MCP tool | [API reference](API-reference) |
| Check the fit for about 300 staff | [Sizing and limits](Sizing-and-limits) |
| See one full design (proxy, adapter, global scope) | [Reference architecture](Reference-architecture) |
| Build a first integration in 30 minutes | [Quickstart: multi-user backend](Quickstart-multi-user-backend) |
| See what is not verified | [Open points](Open-points) |

Older page names still work: [Embedding models](Embedding-models), [Persona and governance](Persona-and-governance) and [The graph](The-graph) point to their new homes.

## The mental model

dm-lite is client/server. You run `dmem serve` (locally as a managed loopback daemon, or on a host) and point clients at it. The CLI, the agent hooks and the MCP server are all thin clients; local versus remote is only the URL.

- **One memory for many tools.** Switch tools, keep the same brain. Any MCP client can connect and receives the persona and protocols too, not only the tools.
- **Tenant and scope.** A tenant is one database and one vector index, the hard boundary. Inside a tenant, a scope labels records by audience (for example one scope per user), and a token fixes which scopes it reads and writes.
- **Typed and curated.** The agent saves distilled records with a kind (decision, lesson, runbook, ...), not raw transcripts. Recall fuses keyword and vector search and drops weak matches.
- **Bitemporal.** It tracks when a fact is true in the world and when you recorded it. Nothing is overwritten.
- **A graph.** Records link to each other, and a new record can supersede an old one. `dmem lint` reports what needs care.
- **Advice versus limits.** A persona or protocol is advice to the model. Tokens, scopes and server refusals are the hard limits ([Governance](Governance)).

## What dm-lite is not

It is the small, single-binary edition: one process, one lock per tenant, no replication and no automatic failover, no encryption at rest, no per-user quota. An enterprise edition (Postgres and Milvus) is being designed for 100,000 and more users; it is not part of dm-lite. Numbers and gaps are on [Sizing and limits](Sizing-and-limits).

## Requirements (short)

Memory use is dominated by the embedding model the server keeps resident. Prebuilt releases ship candle with `BAAI/bge-small-en-v1.5` (typically 0.8 to 1.2 GiB once warm). For English plus Malay and other languages use `intfloat/multilingual-e5-small` by environment override (often 1.2 to 1.5 GiB). Smaller builds exist if you rebuild and accept weaker recall. Full table: [Embeddings and recall](Embeddings-and-recall#footprint-and-requirements).

Next: [Install and first run](Install-and-first-run) or [Architecture](Architecture).
