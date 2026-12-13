# Save, recall, and time travel

**What this page is for.** It covers the everyday commands: saving typed records, recalling them, retracting them, and asking what was true or known at an earlier time.
**Who reads it.** Everyone who uses dm-lite from the CLI, and agent authors who want to know what the tools do. The HTTP routes behind these commands are in [API reference](API-reference).

## Save

Memory is typed. Reach for the command that matches what you are saving:

```bash
dmem remember "Devin is the Windsurf lineage"          # free-form note (--namespace, --valid-from, --valid-to)
dmem log_decision --title "Bet on zvec" --decision "use zvec as the vector store" --rationale "in-process, small, fast"
dmem log_lesson   --title "AVX2 gate"   --lesson "the embedder needs AVX2"
dmem log_incident --title "..." --impact "..." --resolution "..."
dmem log_runbook  --title "..." --steps "..."
dmem log_convention --title "..." --rule "..."
dmem add_reminder --title "ship rc"     --text "tag the release candidate"
```

Each lands as a first-class kind, which is what makes recall and governance work. Agents use the same surface through MCP (`remember`, `recall`, `log_decision`, `log_lesson`, `log_incident`, `add_reminder`, `invalidate`, `forget`, `link`, `unlink`, `links`, `entity`, `reindex_links`). A record's uri is built from its namespace, kind and title (`daimon://resources/notes/decision/bet-on-zvec`); saving the same title again replaces the record in place as a new version.

Typing `[[Another Title]]` in a body links the two records when you save ([Links, supersession and lint](Links-supersession-and-lint)). In a multi-user tenant, a write lands in the scope of your token, or in the scope you name with `dmem --scope <scope>` ([Identity and access](Identity-and-access)).

## Recall

```bash
dmem recall "vector store decision"
dmem recall "vector store" --limit 3 --full         # --full prints each body whole
dmem recall "ACME contract" --expand 0              # content matches only; the default --expand 1 pulls linked records along
dmem recall --explain "login loop after update"     # why each candidate was kept or dropped
dmem recent --limit 5                               # newest, most important records
dmem history "daimon://resources/notes/decision/bet-on-zvec"   # every version of one record
dmem forget "daimon://resources/notes/memory/..."   # retract a record: out of recall, history kept
```

Recall fuses keyword search (SQLite FTS5) and dense vector search (zvec with bge-small embeddings), keeps only hits that pass a relevance floor, ranks them by reciprocal rank fusion and nudges the order by importance and recency. A query that matches nothing relevant returns nothing; the floor is on purpose. The steps and the numbers are in [Architecture](Architecture#recall-pipeline) and [Embeddings and recall](Embeddings-and-recall). The release binaries ship both paths; a plain source build does keyword recall only.

`dmem recall --explain "query"` lists every candidate of the keyword and vector pools with its ranks and scores, whether the floor kept it, why not if it was dropped, and its final rank. It is read-only, covers the whole tenant, and needs a server that serves `/recall_explain`. We ran it:

```
mode hybrid  embedder candle-bge-small  floor on  abs cosine 0.62  abs keyword 0  rel ratio 0.45  pool 12 (keyword 2, vector 7)
final  keyword rank/-bm25 vector rank/cosine state    title
    1  1/4.871            2/0.707            kept     SOP index
    -  -                  3/0.558            dropped  Customer data and handover  [cosine 0.558 below the absolute floor 0.62]
```

`forget` and `invalidate` keep history. They are not erasure. To erase data from the files, use a purge ([Administration](Administration#purge-and-erasure-at-rest)).

## Time travel

dm-lite is bitemporal: it keeps two independent clocks.

- **Valid time:** when a fact is true in the world.
- **System time:** when you recorded it.

The two differ when you learn something late, backdate it, or correct a past belief. Every write is a new version, so nothing is overwritten and the old belief stays recoverable.

By default a save is true from now, open-ended. Give it a valid interval (epoch milliseconds) to backdate or bound a fact:

```bash
dmem remember "role: lead" --valid-from 1709251200000              # true since 1 Mar 2024
dmem remember "promo rate 4%" --valid-from <ms> --valid-to <ms>    # true only over a window
```

Re-saving the same record with a new value splits its valid-time line: the old value stays true up to the change, the new one takes over from there. To end a fact's validity without erasing it (distinct from `forget`, which retracts it from current belief entirely):

```bash
dmem invalidate "daimon://resources/notes/memory/role-lead" --valid-to <ms>   # no longer true from then on
```

Then query either clock, or both. Omit them for the current truth:

```bash
dmem recall "role" --valid-at <ms>                # what was TRUE at that moment (per current belief)
dmem recall "role" --as-of    <ms>                # what you KNEW at that moment (the store's belief then)
dmem recall "role" --as-of <ms> --valid-at <ms>   # both: what you believed then about then
```

We ran these: `--valid-at` one hour after the backdated start returned the record, and `--as-of` at that same instant returned `(no matches for 'role')`, because the store only learned the fact later. Agents reach all of this through MCP: `remember` takes `valid_from` and `valid_to`, `recall` takes `as_of` and `valid_at`, and there is an `invalidate` tool.

To replace a record without deleting it, declare supersession; the old record then leaves recall but stays in history ([Links, supersession and lint](Links-supersession-and-lint#supersession)).

Next: [Links, supersession and lint](Links-supersession-and-lint), [Governance](Governance), [Run as a server](Run-as-a-server).
