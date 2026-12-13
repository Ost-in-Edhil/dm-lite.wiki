# Links, supersession and lint

**What this page is for.** It covers the graph over your records (links, entities, mentions), how a new record replaces an old one without deleting it (supersession), and `dmem lint`, the read-only check that finds stale or broken memory. It replaces the old "The graph" page.
**Who reads it.** Anyone who curates memory: agent users, operators and rule owners.

## Link records

Every record has a `daimon://` uri (recall and `dmem recent` print it). Connect two records with a typed edge:

```bash
dmem link <from-uri> <to-uri> --rel depends_on   # the default rel is "links"
dmem links <uri>                                 # the edges touching a record, both directions
dmem neighbors <uri> --depth 2                   # records reachable within N hops (default depth 1, limit 50)
dmem unlink <from-uri> <to-uri> --rel depends_on # remove an edge
```

A scoped token must use a relation matching `^[a-z][a-z0-9_-]{0,31}$`.

### Links from `[[name]]` references

Write `[[Exact Title]]` (or the slug of a title) in a record body. **A save derives the `links` edge by itself** (since 0.5.11); you do not need to run anything. We saved a record containing `[[Bet on zvec]]` and `[[Not Yet Saved]]`: the first edge appeared at once, and the second appeared when the record `Not Yet Saved` was saved afterwards (a forward reference).

- A name resolves to the live record (not a skill) whose uri is the name or ends in its slug, in the source record's scope or in the global scope. A link never crosses into another scope's record, and a name never resolves into another agent's private `agents/<x>/` tree.
- If more than one record fits, the highest importance wins, then the newest.
- Forgetting or cutting a record drops its edges. Editing a body drops the edges of references it no longer has, except an edge a person made by hand with `link`.
- `dmem reindex_links` is a **repair** that runs the same derivation over everything. You need it only after an old store or a manual edit of the data. It prints, for example, `reindexed: 1 [[link]] reference linked, 0 dangling edges pruned`. It needs a full-tenant token without an agent label.
- A scoped record whose uri another scope also holds derives no edge until it is the only holder again.

Per-prompt recall in your wired agents expands along these edges (default 1 hop, `DM_RECALL_EXPAND`), so a single recall returns a small connected neighbourhood.

## Entities

Mint the recurring nouns in your domain as typed graph nodes, then relate them:

```bash
dmem entity --kind org --name "ACME" --attr sector=public --attr role=client
dmem entity --kind product --name "Widget"
dmem link daimon://resources/entities/org/acme daimon://resources/entities/product/widget --rel uses
```

Entity kinds are `org`, `engagement`, `product`, `solution_stack`, `person`, `framework` and `site`. Attributes are `key=value` pairs; repeat `--attr` for several.

## Entity mentions (mined edges)

Curated edges stay the high-trust graph. A second, retractable pass mines weaker edges:

```bash
dmem reindex_mentions --dry_run  # count only (the flag is --dry_run, with an underscore)
dmem reindex_mentions            # write record -[mentions]-> entity edges
# server: POST /reindex_mentions  {"dry_run": false}
```

Our run printed `mention pairs: 1; would add 1 new `mentions` edge` for the dry run and `mention pairs: 1; added 1 new `mentions` edge` for the real one. Wherever a record's title or body names a canonical entity title in plain text (word boundary, exact case), dm-lite links `record -[mentions]-> entity`. The relation `mentions` is separate from curated `links`, so you can re-run or wipe the pass without touching hand-made edges. Re-running adds nothing twice. Aliases come from the title only (parenthetical strip, `/` variants). Like `reindex_links`, this needs a full-tenant token without an agent label.

## Browse the graph

```bash
dmem ui --open               # default 127.0.0.1:8088, also opens your browser
dmem ui --addr 127.0.0.1:9000
```

`dmem ui` serves a small embedded viewer of the graph. Read what it shows and with whose token before you start it:

- It has **no authentication**. Anyone who can reach the port can read the graph: any user or process on the same host. The `Host`-header check only stops DNS rebinding from a web page (we ran it: `127.0.0.1` gave 200, `Host: evil.example.com` gave 403); it is not a login.
- **On a logged-in client it shows the server's tenant, not a local file.** `dmem ui` opens memory the same way every other command does: with a `[server]` block or `DM_ENDPOINT` it fetches up to 5,000 recent records and 20,000 edges from the remote tenant **using your token**, and serves them to the local port. We ran it with `DM_ENDPOINT` and a tenant token: `GET /graph` on `127.0.0.1` returned that tenant's nodes with no credential. Without a server link it reads the local store.
- So use it only on a host with no other users or untrusted processes, keep the default loopback bind (`127.0.0.1`), reach it over an SSH tunnel if the browser is elsewhere, and **stop it (Ctrl-C) when you are done**. Do not leave it running, and do not run it as a service.

## Supersession

A new record can replace an old one without deleting it. Declare it at save time or later:

- MCP `remember` or `log_decision` with `supersedes: [uri, ...]`. Each uri must be a live record the caller can see and may supersede; this is checked before anything is saved.
- `dmem link <new uri> <old uri> --rel supersedes` or `POST /link` with `rel: "supersedes"` for records that already exist.

```bash
dmem --scope '' link daimon://resources/policies/memory/travel-policy-economy-class-for-flights-under-5-hours \
                     daimon://resources/policies/memory/travel-policy-economy-class-for-flights-under-6-hours --rel supersedes
# linked ... -[supersedes]-> ...
dmem --scope '' unlink <same two uris> --rel supersedes     # the old record is recalled again
```

What it does:

- Recall (`recall`, the graph-expanded recall and the hook's recall) leaves out a record that a **live newer record** supersedes. Nothing is deleted: `history` and as-of recall still find the old one.
- If the newer record is forgotten, the old one comes back. Two records that supersede each other both stay. A reader who cannot see the newer record still gets the old one.
- A scoped writer may supersede only records it owns (the same rule as `forget`), so it cannot hide an organisation record from everyone who reads its room. A supersession is bound to the scope of the new version and to the scope of the record it hides.
- dm-lite never guesses supersession. On a hand-labelled sample, neither word overlap nor embedding cosine could tell a superseding record from a related one. `dmem lint` lists *candidates*; you decide.
- A supersession ends with the version that made it or the version it hid. A recall that hides superseded records widens its pool while any exists, so it still returns `limit` records unless most of its best hits are superseded.

How to change a governance rule with supersession or re-saving is in [Governance](Governance#change-a-rule-safely).

## Lint

`dmem lint` reads the whole store and reports. It never writes and never bumps an access signal. It needs a full-tenant token without an agent label.

```
records: 21 live (agent_lesson 1, decision 1, incident_summary 1, memory 13, ...)
links: 1 references, 1 resolved, 0 without an edge, 0 unresolved, 0 ambiguous
records a newer one may replace: 1 pair(s)
  1.00  daimon://resources/policies/memory/travel-policy-economy-class-for-flights-under-6-hours  ->  daimon://resources/policies/memory/travel-policy-economy-class-for-flights-under-5-hours
unused for 180 days: 1 record(s), 1 never recalled
empty body: 0
persona and protocols: 2 record(s), 95 chars (about 23 tokens)
```

How to act on it:

- `without an edge` should always be 0. If not, run `dmem reindex_links` (a repair).
- "may replace" pairs: if the newer record really replaces the older one, declare it: `dmem --scope '' link NEW OLD --rel supersedes`. dm-lite does not guess this.
- Unused records: review, then `forget` or leave. `--stale_days N` sets the age.
- Session-start size: see [Governance](Governance#the-session-start-byte-budget).
- `--similar X` (0.3 to 1.0) sets the word overlap for pairs. It looks at the 50,000 most important live records and 200,000 edges; `truncated` says when that cut in.

On a tenant with the explicit-write-scope policy, `lint` counts as a full-tenant operation that needs a named scope: run `dmem --scope '' lint` (without it the server answers `lint needs a full-tenant token`). Run it on a schedule (weekly) and send the output to the people who own the rules.


Next: [Governance](Governance), [Administration](Administration), [API reference](API-reference).
