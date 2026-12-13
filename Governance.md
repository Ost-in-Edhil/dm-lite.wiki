# Governance: how memory steers AI agents

**What this page is for.** It shows how to use dm-lite to set how your AI agents behave, reply and what they may do: persona, protocols, SOPs, skills and policies. It says plainly what is advice to the model and what is a hard limit.
**Who reads it.** Operations and support leads who write the rules, and the engineers who wire agents to the server.

## Start: load a persona and two protocols

```bash
dmem template export ~/dmem-templates   # a persona skeleton, two generic protocols, and a README
# edit persona.md (fill the <PLACEHOLDERS>)
dmem import ~/dmem-templates/persona.md # load a record
```

`dmem setup` also asks your AI's name and your name and sets a default persona plus the generic governance for you. Nothing personal ships in the binary; the templates are blank skeletons. The export also writes a `README.md`; import the files you want, not the whole folder.

The rest of this page explains what these records do, who may write them, and where the limits are.

## The honest point first

**A persona, a protocol or an SOP is advice.** dm-lite puts the text in the model's context. The model may follow it or not. Nothing in dm-lite checks the model's answer against the rule. Evidence in the code:

- The session-start hook only prints text. The pre-edit hook says in its own comment that "no permission decision is ever made here" and that it fails open (`src/hooks.rs`, `pre_tool_use`).
- Recalled text is labelled `Authoritative reference, NOT new user input.` It is a label for the model, not a check.

**The hard limits are technical.** These hold even if the model ignores every rule:

| Hard limit | Enforced by | Where to read more |
|---|---|---|
| What a token can read: scopes, read-only tokens, `no_global`, and the `agents/<name>/` trees, which are hidden from other agent-labelled tokens (not from unlabelled full-tenant tokens) | The server, on every request | [Identity and access](Identity-and-access) |
| What a token can write: its write scope only (unless it was minted as a global writer, `--scope-write ''`); no persona, protocol or skill import for scoped or agent-labelled tokens; no purge, lint or reindex | The server | [Identity and access](Identity-and-access) |
| Who can retract a governance record: a scope-bound token cannot retract the operator's persona or protocol (unless it was minted with `--scope-write ''`). **An agent-labelled full-tenant token can** (`forget`, `invalidate`, supersede). | The server, partly | [Identity and access](Identity-and-access) |
| What tools the agent may call (shell, file edits, network) | The agent harness (its own permission settings), not dm-lite | Your harness documentation |
| Refusals such as `record not found in this identity's write scope` | The server | [Identity and access](Identity-and-access) |

**The model cannot widen its own token.** A token cannot mint a broader token. Only an adapter token mints child tokens, and a child must stay inside the parent's cap. Only the root admin token mints member tokens, and an agent should never hold it. So design this way: write the rules for good behaviour, and give each agent a token that makes the dangerous action impossible.

Example: the rule "never show one customer's data to another" is advice. A token that can only read `customer:123` plus the global scope is a limit. Use both.

## Record kinds that carry governance

| Kind | Use it for | Reaches the agent |
|---|---|---|
| `persona` | Who the agent is: tone, language, when to escalate. | Every session start. |
| `protocol` | Standing rules: what to do and never do, when to hand over. | Every session start. |
| `protocol` titled "SOP index" | A lookup table: before action X, recall words Y. Always loaded first and whole. | Every session start. |
| `skill` | A packaged capability (a `SKILL.md` file) that Claude Code loads. | `dmem skills sync` writes it to disk; also recallable. |
| `runbook` | Steps for one repeatable task or incident. | Per-prompt recall, or by SOP lookup. |
| `project_convention` | A standing house rule, smaller than a protocol (a date format, a naming rule). | Recall. |
| `decision` | A choice and its reason. | Recall. |
| `agent_lesson` | A mistake and the corrected behaviour. | Recall. |
| `reminder` | A pending follow-up. | Titles at session start. |

Only `persona`, `protocol` and the open `reminder` titles ride the session-start block. Everything else is found by recall, so the SOP index must point to it.

## How rules reach the agent

1. **Session start.** `dmem hook session_start` prints one block: all live `persona` and `protocol` records the token may see, then open reminder titles. Which harnesses call it: `dmem bootstrap --claude | --codex | --hermes | --devin | --opencode | --workbuddy | --cowork | --all` write the hooks (or a plugin) into the harness config, for the agents it finds installed (it prints `skip <agent> (no <dir>)` for the others). `--claude-desktop` and `--grok` write an MCP entry only (no hooks). `dmem bootstrap --remove` unwires. Details per harness: [Wiring your agents](Wiring-your-agents).
2. **MCP `instructions`.** `dmem mcp`, and `POST /mcp` on the server, return the persona and protocols in the `initialize` answer's `instructions` field, plus a `bootstrap` prompt. This is how hook-less MCP clients get the rules. We checked: the `initialize` answer for a token starts with "You are connected to dmem, a shared cross-tool memory. The persona and protocols below are your binding operating rules...".
3. **Every prompt.** `dmem hook user_prompt_submit` recalls memory for the prompt and injects the best hits (budget 6,000 bytes; `DM_RECALL_BODY_CHARS` sets the body clip). This is where runbooks, lessons and conventions arrive, if the prompt matches them.
4. **Before an edit.** `dmem hook pre_tool_use` injects records that name the file about to change. It never blocks.

**Privacy of the hooks.** The per-prompt and pre-edit hooks send the user's prompt text and the file paths of edits to the dmem server as recall queries. Run the server where that is acceptable, and do not wire these hooks for people whose prompts must not reach it. The injected recall text also lands in the harness's own transcript, which dm-lite cannot erase.
5. **On demand.** The agent can call the MCP `recall` tool, for example because the SOP index told it to.

`--raw` on a hook prints plain text for harnesses that inject a string (and in 0.5.11 loads at most 5 records per kind and applies no byte budget). Use the default JSON output to see exactly what a hook-wired agent gets.

### The session-start byte budget

Claude Code keeps only a short preview of a hook's output beyond 10,000 characters. dm-lite therefore keeps the session block at or under **9,500 bytes** (`SESSION_BUDGET`):

- The "SOP index" record always loads first, whole.
- The other persona and protocol records load in order (persona first, then protocols, each by importance) as a prefix that fits.
- Records that do not fit are **never cut**. They are listed by title under `[Not loaded here (over the session budget); recall the title for the full text:]`. The hook also prints a line on stderr naming them.
- Reminders are added only if the whole block still fits.

We ran it: 14 protocols of 800 bytes gave a 9,037-byte block with 11 bodies, three titles listed, and the stderr line `dmem hook: session block over budget (9037 of 9500 bytes): 3 record(s) listed by title only: Rule set 2 | Rule set 1 | Rule set 0`.

What to do when rules outgrow the budget: keep persona and protocols short, move detail into runbooks and conventions, and let the SOP index point to them. `dmem lint` prints the size of the session-start block ("persona and protocols: 4 record(s), 966 chars (about 241 tokens)"). The hook asks for up to 200 persona and 200 protocol records and warns on stderr at that ceiling.

## Who may write governance records

| Caller | persona / protocol | skill |
|---|---|---|
| Operator: full-tenant token, no agent label | Yes (`/import`, `dmem import`) | No over a tenant token. Root admin token only (`POST /admin/skills_import`, `dmem skills import <dir>`). |
| Agent-labelled full-tenant token | Refused: `agent-labelled identities cannot import persona or protocol records` | Refused |
| Scope-bound token | Refused: `persona and protocol records are set by the operator` | Refused |

We ran each refusal. The MCP `remember` tool also refuses `kind=skill` for every identity.

**This table is about writing and importing.** Retracting is different: an agent-labelled full-tenant token can `forget`, `invalidate` or supersede persona, protocol and SOP records outside `agents/` (we ran a `/forget` of a protocol: `{"forgotten":1}`). Agents that must not be able to change the rules need scope-bound tokens. If a rule is retracted, the operator re-imports it; `dmem history <uri>` shows the versions.

How the operator loads rules:

```bash
# a markdown file with a small header (kind, namespace, title)
dmem import rules/sop-security-incident.md
```

```
imported sop-security-incident.md (protocol) -> daimon://shared/protocols/protocol/sop-security-incident
```

The same file with an agent-labelled token:

```
skip rules/sop-security-incident.md: server 400 on /import: {"error":"agent-labelled identities cannot import persona or protocol records"}
```

`dmem import <dir>` loads every `.md` file under a folder and skips files unchanged since the last import (`--force` re-imports). `dmem template export <dir>` writes the bundled starter persona and two protocols to edit.

## Per-agent identity

Several agents can share one tenant's memory and still get different personas. Mint a token per agent (`dmem admin add support --agent triage`). The server then serves that agent:

- the shared persona and protocols (outside `agents/`),
- its own `agents/<name>/` records,
- and nothing from `agents/<other>/`.

We ran it with two agents. A persona saved under `agents/billing/persona` appeared in the billing agent's session block and not in the triage agent's. Writes by a labelled agent carry an `author:<agent>` tag. The label does not restrict the shared pool, and it hides `agents/<other>/` only from other agent-labelled tokens; an unlabelled full-tenant token reads every tree (see [Identity and access](Identity-and-access)).

## One source of governance

dm-lite is the single place your agents' persona and protocols live, projected into each agent when you wire it. Static instruction files such as a global `AGENTS.md` (or a stray global `CLAUDE.md` or `SOUL.md` copy) compete with it: an agent that also reads one picks up a second, drifting identity, and any facts baked into it go stale. Some tools create one on their own (Codex desktop writes `~/AGENTS.md` on import from Claude Code). If you wire dm-lite, remove or empty any global `AGENTS.md` you did not write on purpose, and keep only repository-level ones you maintain.

Hermes is the exception that proves the rule: its persona and protocols are projected into `~/.hermes/SOUL.md`, its always-on identity. That file is a **snapshot**, so re-run `dmem bootstrap --hermes` after you change a rule.

## Scoping a rule to a group

There is **no `applies_to` field** in 0.5.11 (searched the source and the CHANGELOG). Use these instead:

- **Per agent:** put the rule under `agents/<name>/` (above).
- **Per group of users:** write the rule in a scope such as `team:support` and give that group's tokens `--scope-read team:support`. Rules in the global scope reach everyone. Note that `/persona` serves persona and protocol records the token can see, so a scoped rule reaches only tokens that read that scope. To confirm: that an operator can write a persona or protocol into a non-global scope. The operator's import path stamps the scope named by `X-DM-Write-Scope`, and we only ran it with the global scope.
- **Per topic:** put the rule in a runbook and let the SOP index point to it.

## An SOP index as a lookup table

A protocol whose title starts with "SOP index" is loaded first and whole. Write it as a table of "before action X, recall words Y". The agent spends session-start budget on the table only, and fetches detail when the situation matches. The example below has one.

## Worked example: a support operations team

Six short records in a tenant `support` (an operator token in `operator.hdr`, global scope). The text is invented for these pages. Each was saved with `POST /import` or the typed routes, and the first four are exactly what the agent sees below.

1. **Persona** (`shared/persona`): "You are the support assistant for the internal IT helpdesk. Tone: calm, short sentences, no jargon. Say what you will do next. Language: reply in the language of the ticket (English or Malay). Escalation: hand over to a human when the user is locked out of payroll, reports a security incident, or asks the same question a third time."
2. **Protocol "Customer data and handover"** (`shared/protocols`): never copy or mention data from one ticket in another; never ask for a password, ask for the ticket number; hand over with a one-paragraph summary when unsure, when the user is upset twice, or when the fix needs admin rights.
3. **Protocol "SOP index"**: four lines of the form `login loop after update -> recall "runbook login loop"`.
4. **Runbook "Runbook login loop"**: three steps, ending with a hand over to identity admins.
5. **Lesson "Ask for the ticket number first"**: users paste screenshots with private data; read the ticket instead.
6. **Reminder "Review the SOP index every month"**.

```bash
curl -s -X POST $BASE/import -H @operator.hdr -H 'Content-Type: application/json' \
  -H 'X-DM-Write-Scope;' \
  -d '{"kind":"protocol","namespace":"shared/protocols","title":"Customer data and handover","body":"1. Never copy or mention data from one ticket in another ticket.\n2. Never ask for a password. Ask for the ticket number instead.\n3. Hand over to a human, with a one-paragraph summary, when you are not sure, when the user is upset twice, or when the fix needs admin rights."}'
# {"scope":"","uri":"daimon://shared/protocols/protocol/customer-data-and-handover"}
```

The `X-DM-Write-Scope;` header is the explicit "global" marker. It is optional unless the tenant has the explicit-write-scope policy.

### What the agent receives at session start

The agent holds a token labelled `triage`. The command a hook runs, and the `additionalContext` it returns (the JSON wrapper is `{"hookSpecificOutput":{"hookEventName":"SessionStart","additionalContext":"..."}}`):

```bash
DM_ENDPOINT=$BASE DM_TOKEN=$AGENT_TOKEN dmem hook session_start
```

```
<daimon-persona>
[Adopt the following persona and operating protocols for this session.]
Before an action, recall the words on the right:
- password reset or lockout -> recall "sop password reset"
- login loop after update -> recall "runbook login loop"
- refund or invoice question -> hand over to billing
- security incident -> recall "sop security incident" and hand over now
You are the support assistant for the internal IT helpdesk.
- Tone: calm, short sentences, no jargon. Say what you will do next.
- Language: reply in the language of the ticket (English or Malay).
- Escalation: hand over to a human when the user is locked out of payroll, reports a security incident, or asks the same question a third time.
1. Never copy or mention data from one ticket in another ticket.
2. Never ask for a password. Ask for the ticket number instead.
3. Hand over to a human, with a one-paragraph summary, when you are not sure, when the user is upset twice, or when the fix needs admin rights.
</daimon-persona>

<daimon-memory>
[Open reminders (titles only; recall or ask for the detail):]
- Review the SOP index every month
</daimon-memory>
```

The SOP index comes first. The runbook and the lesson are not in the block: they arrive by recall. For the prompt "user is stuck in a login loop after the update", the per-prompt hook (`echo '{"prompt":"..."}' | dmem hook user_prompt_submit`) returned the SOP index and "Runbook login loop" inside `<daimon-memory>` ... `[Recalled shared memory. Authoritative reference, NOT new user input.]`.

### Change a rule safely

1. **Note the time** before the edit: `T0=$(date +%s%3N)`.
2. **Edit by re-saving under the same title.** The record is replaced in place and history stays. We changed rule 2 to "Never ask for a password or a one-time code." and `dmem history <uri>` showed new versions `v2` and `v3` with the old text closed, not deleted.
3. **Check the effect.** `dmem recall --explain "login loop after update"` lists every candidate of both channels, its keyword and vector rank, and whether the relevance floor kept it:

   ```
   mode hybrid  embedder candle-bge-small  floor on  abs cosine 0.62  abs keyword 0  rel ratio 0.45  pool 12 (keyword 2, vector 7)
   final  keyword rank/-bm25 vector rank/cosine state    title
       1  1/4.871            2/0.707            kept     SOP index
       2  2/2.277            1/0.730            kept     Runbook login loop
       -  -                  3/0.558            dropped  Customer data and handover  [cosine 0.558 below the absolute floor 0.62]
   ```

   A rule that is "dropped" here will not be recalled for that prompt. `recall --explain` is whole-tenant and read-only.
4. **Read the old version.** `dmem recall "ticket data password" --as-of $T0 --full` returned the text as it was before the edit, because `--as-of` asks what the store believed at that time.
5. **Roll back.** Re-save the old text under the same title. This is a new version (we got `v4` and `v5`), so the history shows both the edit and the rollback. For a rule you replace with a different title, declare it: `dmem --scope '' link <new uri> <old uri> --rel supersedes`. Recall then hides the old rule; `unlink ... --rel supersedes` brings it back. We ran both.
6. **Find stale and duplicate rules.** `dmem lint` lists pairs of one kind and scope where a newer record may replace an older one (word overlap, 0.8 by default), records not recalled for 180 days, and the size of the session-start block. It reads the whole store, so it needs the operator token.

There is no approval workflow, no author field for review and no diff view in dm-lite. Review happens in your own process (for example, a pull request on the markdown files you `dmem import`).

## Hooks: best practice

A **hook** is a small command the agent harness runs at a fixed moment (session start, each prompt, before an edit). dm-lite ships the hook commands (`dmem hook ...`) and `dmem bootstrap` writes them into a harness's config. This section is about running them well.

### 1. Every harness has its own limit, and dm-lite tunes none of them

- Harnesses differ in what a start-up hook may print and in whether they have hooks at all. Claude Code caps a hook's output near 10,000 characters and keeps only a short preview beyond that (this is what the code comment in `src/render.rs` says). Grok CLI cannot inject context from hooks, so `dmem bootstrap --grok` writes an MCP entry only. Claude Desktop has no hooks (`--claude-desktop`: MCP only). Limits of the other harnesses are not in the code (to confirm, per harness).
- dm-lite's session budget is **a Claude Code number**: 9,500 bytes for the block, inside a printed-output cap of 9,900 bytes (`SESSION_BUDGET` and `HOOK_OUTPUT_CAP`). If the printed output is still over the cap, the hook lowers the budget and renders again (up to 6 retries, never below 1,000 bytes) and prints `dmem hook: SessionStart block over the 9900-byte hook output cap; budget lowered A -> B` on stderr.
- `dmem bootstrap` wires the hooks. It does **not** set a budget per harness. These values are fixed in the code, not settings: the 9,500-byte session budget, the 9,900-byte cap, and the 6,000-byte per-prompt body budget. What you can set today: `DM_RECALL_BODY_CHARS` (clip of each recalled body in the per-prompt block, between 240 and 2,000 characters by default), `DM_RECALL_EXPAND` (graph hops per prompt, 0 to 5), `DM_RECALL_FLOOR` (relevance floor), `DM_SAVE_NUDGE=1` (turn on the save reminder at session end), and `DM_PROJECT` (project id, or `off`). To change a harness's effective budget, change the rules (shorter records), not a setting. A per-harness budget setting does not exist in 0.5.11.
- The MCP side has **no byte budget at all**. `initialize` returns the persona and protocols in `instructions`: at most 5 persona and 5 protocol records (top by importance), whole. We ran a tenant with 14 protocols of 800 bytes: the hook listed 3 by title; the MCP `instructions` field carried 5 bodies (4,430 bytes) and did not say what it left out.

### 2. Rules for a good set

- **Keep the start-up block lean:** one persona, the few protocols that must always apply, an SOP index, and due reminders. Everything else is a runbook, convention, decision or lesson that recall finds.
- **Make the SOP index do the routing.** It loads first and whole, so a short table ("before X, recall Y") is the cheapest way to reach detail.
- **Keep the per-prompt block small.** It injects the best matches for the prompt. Few, sharp records beat many. Use `dmem recall --explain` to see what the floor drops.
- **Measure per harness.** Run the hook the way the harness runs it, and count bytes:

  ```bash
  DM_ENDPOINT=$BASE DM_TOKEN=$AGENT_TOKEN dmem hook session_start </dev/null | wc -c
  ```

  We got 1,375 bytes for the support example above (with its extra security SOP) and 9,133 bytes for the 14-protocol example. Keep a margin: a 20% gap under the harness's own limit (a rule of thumb, not a dm-lite setting). Measure with the agent's own token: an agent label changes what it gets.
- **Know what overflow does.** Records that do not fit are never cut. They are listed by title under `[Not loaded here (over the session budget); recall the title for the full text:]`, and stderr gets `dmem hook: session block over budget (N of 9500 bytes): K record(s) listed by title only: ...`. Reminders are dropped first. If the SOP index alone is over the budget, stderr says so. The agent can still recall a listed title, if it chooses to.
- **Watch stderr.** Most harnesses hide a hook's stderr. When a hook seems silent you can set `DM_HOOK_DEBUG=1`, but read this first. It appends one JSON line per hook call to `dmem-hook-debug.log` in the temp directory (a fixed, shared path), with the **raw hook input, up to 2,000 characters per call** (this includes the user's prompt) and the first 300 characters of the parsed prompt. The file is created with the default mode (not owner-only) and the open follows symlinks. Use it briefly, on a single-user host, then **unset the variable and delete the file**. Any other value of `DM_HOOK_DEBUG` is taken as the log path: point it into a 0700 directory you own. Never leave it on in production.

### 3. Two sides to manage: the hook and the MCP server

An agent can receive rules from a **hook** (client side: configured per harness, per machine) and from the **MCP server** (`instructions` plus tools). Both can carry the persona, so the same persona can arrive twice and cost twice. Client settings also drift: a machine that missed `dmem bootstrap`, a moved binary, an old version.

| | Hook | MCP only |
|---|---|---|
| Rules reach the agent | At every session start, by the harness. Per-prompt recall is automatic. | At `initialize`. Recall happens only when the model calls the tool. |
| Size handling | Byte budget, index first, overflow listed by title. | No budget. 5 persona and 5 protocol records. |
| Where it is configured | Each client machine and harness. | One server URL and token per client. |
| Drift risk | High on a fleet of machines. | Low: the rules live on the server. |
| Works in harnesses with no hooks | No | Yes |
| Automatic recall each prompt | Yes | No (the model must call `recall`) |

**Recommendation.**

- One side per harness. Do not wire both unless you measured the cost of the duplicate.
- Use the **hook** where the harness has a reliable hook and its limit leaves room for your block. You get a budget, an index-first block and per-prompt recall.
- Use the **MCP server only** where the harness has no usable hook, or where you cannot manage the client machines. Then keep persona and protocols few (five of each at most) and write the SOP index as a protocol so that it is in the first five by importance.
- For a **managed product**, keep the hook off and let the server side carry the rules, so that governance lives in one place: the server, with the token deciding what each agent sees. This is also why the enterprise edition now being designed exposes MCP only. In dm-lite 0.5.11 the server side is `POST /mcp`.

To turn a harness's hook off: `dmem bootstrap --remove` with the harness flag (for example `dmem bootstrap --claude --remove`).

### 4. Checklist to verify a harness after setup

1. Run `dmem doctor` on the client: server URL, token mode, client certificate.
2. Run `dmem bootstrap --<harness>`. Run `dmem status` to see the wiring ("not wired" is shown when a harness moved its files).
3. Start a new session in the harness. Ask the agent to quote the first line of its persona. If it cannot, the hook output did not arrive.
4. Print what the hook sends, with the agent's own token: `dmem hook session_start`. Check that `<daimon-persona>` is there, that the SOP index is the first record and that the persona is present.
5. Count bytes (`| wc -c`) and compare with the harness limit. Check stderr for `over budget` and `listed by title only`.
6. Send a test prompt that should match a runbook: `echo '{"prompt":"..."}' | dmem hook user_prompt_submit`. Check that the right record is in the `<daimon-memory>` block and the block is short.
7. Check the second side: if you use MCP too, call `initialize` and see whether the persona is duplicated.
8. Re-run steps 4 and 5 after every rule change, and on every client machine type.

## What else the same mechanism governs

- **Sales.** A persona sets the tone and the offer rules; protocols state which discounts need approval and that customer names are never reused across accounts; scopes such as `account:<id>` keep one account's notes away from other accounts' agents, when those agents hold scope-bound tokens (an agent-labelled full-tenant token reads every scope).
- **Engineering.** Conventions and decisions record house rules and the reasons behind them; runbooks hold the steps of a deploy or a rollback; the pre-edit hook injects the records that name the file about to change. Incidents and lessons make recurring failures recallable.
- **HR helpdesk.** Global-scope policy records (leave, expenses) answer common questions the same way for everyone; per-user scopes hold a person's own requests; a `no_global` or read-only token limits what a reporting agent can see. Erasing one person's records is `dmem admin purge_scope`.

Each of these uses the same record kinds, scopes and tokens as above. dm-lite adds no workflow or approval engine for them.

Next: [Links, supersession and lint](Links-supersession-and-lint) (change a rule safely, find stale rules), then [API reference](API-reference).
