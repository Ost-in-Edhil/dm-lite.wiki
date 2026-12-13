# Wiring your agents

**What this page is for.** It shows the one command per agent that installs the lifecycle hooks and registers the dmem MCP server, and what each harness does with them.
**Who reads it.** Anyone connecting Claude Code, Codex, Hermes, OpenCode, Devin, Grok CLI, Claude Desktop, Claude Cowork or WorkBuddy to dm-lite.

One command per agent. It installs the lifecycle hooks (persona on session start, relevant memory recalled each prompt, a save nudge) and registers the dmem MCP server (the `remember`, `recall` and `log_*` tools), then migrates off any older daimon wiring.

```bash
dmem bootstrap --claude          # Claude Code
dmem bootstrap --devin           # Devin CLI
dmem bootstrap --codex           # Codex
dmem bootstrap --hermes          # Hermes
dmem bootstrap --opencode        # OpenCode
dmem bootstrap --grok            # Grok CLI (MCP only, no hooks)
dmem bootstrap --workbuddy       # WorkBuddy / CodeBuddy
dmem bootstrap --claude-desktop  # Claude Desktop (MCP only, no hooks)
dmem bootstrap --cowork          # Claude Cowork (macOS)
dmem bootstrap --all             # every agent it finds
dmem bootstrap --remove --claude # undo (per agent, or --all)
```

`bootstrap` wires only agents that are installed. For an agent whose config folder it does not find it prints `skip <agent> (no <folder> found)` and changes nothing. With no flag it changes nothing and lists the flags. Run `dmem status` afterwards to see the wiring per agent (`not wired` shows when an agent moved its files).

## Per-harness notes

Each harness injects differently, so a few one-time things:

- **Claude Code, Devin**: hooks live in the agent config (`~/.claude/settings.json`, `~/.config/devin/config.json`); the MCP server is added through `claude mcp add` or `devin mcp add`. Injection is silent.
- **Codex**: MCP lives in `~/.codex/config.toml`; the hooks ship as a small plugin that bootstrap installs with `codex plugin add` (the `codex` CLI must be on PATH, else run `codex plugin add dmem@dmem` yourself). On the next session Codex asks once to TRUST the hooks, and it echoes the injected context to the terminal (expected, not a bug).
- **Hermes**: MCP lives in `~/.hermes/config.yaml`; recall rides a `pre_llm_call` hook; persona and protocols are projected into `~/.hermes/SOUL.md` (Hermes's always-on identity), a snapshot you refresh by re-running `dmem bootstrap --hermes` after changing them. Restart Hermes once after wiring.
- **OpenCode**: bootstrap writes a small TypeScript plugin under `~/.config/opencode` (persona on session start, recall each prompt, an idle save nudge) and adds an `mcp.dmem` entry to your OpenCode config (`opencode.jsonc`, `opencode.json` or `config.json`, whichever exists). Plugins load at startup, so restart OpenCode once.
- **Grok CLI** (needs a build newer than 0.1.1): MCP only. Grok's hooks are observe or block only and cannot inject context, so there is no hook plugin; bootstrap adds the dmem MCP entry (`grok mcp add dmem -- dmem mcp`). The persona and protocols ride the MCP `initialize` instructions where Grok shows them, and recall is tool driven: fire the `bootstrap` and `recall` prompts, or ask it to recall.
- **WorkBuddy** (CodeBuddy runtime): hooks in the Claude Code shape plus a `.mcp.json`; bootstrap also projects the persona into WorkBuddy's `SOUL.md`, `IDENTITY.md` and `USER.md` and turns off its native auto-memory so dmem stays the single source. (From `dmem bootstrap --help`; not run here.)
- **Claude Desktop**: MCP only, no hooks, so it gets one `mcpServers.dmem` entry in `claude_desktop_config.json`. It reads the persona and protocols from the MCP `initialize` instructions, and you can pull the current persona plus open reminders on demand with the `bootstrap` prompt (and recall with the `recall` prompt). Quit and relaunch Claude Desktop once after wiring; it reads the config only at launch.
- **Claude Cowork** (macOS): Cowork is Claude Desktop's agentic mode. It runs the Claude Code engine with a per-session config directory, so the hooks `--claude` writes never load there. `--claude-desktop` already gives Cowork the tools and the persona (both ride MCP) but not the per-prompt recall. `dmem bootstrap --cowork` installs a hooks-only plugin into every Cowork workspace on the machine (persona and recent context at session start, recall on each prompt), ensures the Desktop MCP entry, and writes a fallback `.plugin` file under `~/.daimon/cowork-plugin/` that you can upload in Claude Desktop settings. The direct install relies on the app's on-disk plugin layout, which is not a published interface; start a new Cowork session after running it. The hooks carry the absolute path of `dmem`: if the binary moves, run `dmem bootstrap --cowork` again. `dmem bootstrap --cowork --remove` removes it from every workspace.

The hooks print what they inject on stdout. Each harness has its own limit on how much a start-up hook may print, and `dmem bootstrap` does not tune a budget per harness. Read "Hooks: best practice" in [Governance](Governance#hooks-best-practice) before you wire a fleet of machines.

To debug a silent hook, `DM_HOOK_DEBUG=1` writes a log of raw hook input to a fixed temp path. Read the warning in [Governance](Governance#hooks-best-practice) first: it records prompts.

## Any other client

dm-lite speaks MCP over stdio directly, and over HTTP on a server (`POST /mcp`):

```bash
dmem mcp
```

A hook-less MCP client still gets governance, not just tools: the server carries the persona and protocols in its `initialize` instructions (at most 5 persona and 5 protocol records), and exposes a `bootstrap` prompt (persona, protocols, open reminders) and a `recall` prompt. The 13 tools are listed in [API reference](API-reference#mcp-over-http-post-mcp). What it cannot get without a hook is the automatic per-turn recall and the save nudge; fire the `bootstrap` and `recall` prompts to pull memory on demand.

## One source of governance

dm-lite is where your agents' persona and protocols live; they are projected into each agent at wiring time. A global `AGENTS.md` (or a stray global `CLAUDE.md` copy) competes with this and becomes a second, drifting identity. If you wire dm-lite, remove or empty any global `AGENTS.md` you did not write on purpose. See [Governance](Governance#one-source-of-governance).

Next: [Save, recall, and time travel](Save,-recall,-and-time-travel), [Governance](Governance).
