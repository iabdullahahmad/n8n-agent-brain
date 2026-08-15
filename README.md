# n8n Agent Brain

An Obsidian vault that acts as the long-term memory for an AI agent whose job is to **turn a plain-language problem case into a working, validated n8n workflow**.

Give the agent a sentence like *"when a form is submitted, validate the email and add the row to my Google Sheet, notify me on Slack if it fails"* — it reads this vault, picks the right skills and pattern, builds the workflow, produces the JSON file, and logs what it did.

## Why this exists

Most "give an AI agent n8n knowledge" setups either:
- dump raw docs into a huge system prompt (expensive, stale, unstructured), or
- give the agent no persistent memory at all, so it re-explains/re-derives n8n conventions from scratch every session.

This vault instead structures n8n knowledge as **atomic, linkable notes** the agent can selectively load, plus a **standard build loop** (request → design → JSON → validate → log) so output is consistent and auditable across sessions.

## What's inside

| Folder | Purpose |
|---|---|
| `00-Overview/` | Mission, the agent's operating loop, tech stack reference, and a skill index dashboard |
| `01-Skills/` | 15 atomic notes, one per n8n skill (agents, code JS/Python, error handling, expressions, MCP tools, multi-instance, node configuration, self-hosting, subworkflows, validation, workflow patterns, binary/data, code tools, and the meta-skill that routes between them) |
| `02-Workflow-Patterns/` | Reusable, named workflow shapes (trigger→validate→act→notify, AI agent with tools, file ingestion, data transform, error notification, MCP-exposed workflow, modular subworkflow pipeline) |
| `03-Generated-Workflows/Design-Notes/` | One note per problem request and per built workflow — **current state only** |
| `03-Generated-Workflows/JSON/` | The actual `.json` files, importable straight into n8n |
| `04-Logs/` | Three **separate**, append-only log files (`Workflow-Updates.md`, `Errors.md`, `Skill-Updates.md`) — history lives here, never inline in the design notes, to keep those notes cheap for the agent to re-read |
| `05-Prompts/` | The system prompt to load into whatever agent (Claude Desktop/Cursor via `n8n-mcp`, or an n8n Agent node) operates this vault |
| `Templates/` | The four templates the agent fills in every time: skill note, workflow request, generated workflow, log entry |

A worked example ships in the vault — `WR-2026-08-15-01` → `WF-2026-08-15-01` → its real JSON file — so you can see the full loop end to end before running your own.

## How the agent uses it

```
Problem case (you)
      │
      ▼
Templates/T-Workflow-Request.md  →  03-Generated-Workflows/Design-Notes/
      │
      ▼
Skill selection (00-Overview/Skill-Index.md routes to 01-Skills/)
      │
      ▼
Templates/T-Generated-Workflow.md  (trigger, nodes, error strategy)
      │
      ▼
Build JSON via n8n-mcp (query live node schemas, don't guess)
      │
      ▼
Validate (13-n8n-validation-expert checklist)
      │
      ▼
03-Generated-Workflows/JSON/WF-<id>.json  +  04-Logs/Workflow-Updates.md entry
```

Full detail: [`00-Overview/How-The-Agent-Works.md`](00-Overview/How-The-Agent-Works.md).

## Setup

1. **Obsidian**: open this folder as a vault. Install the community plugin **Dataview** (required — powers `_Home.md` and `Skill-Index.md`). Templater is optional if you want the `{{date}}` placeholders in `Templates/` auto-filled.
2. **The agent side**: install and configure [`n8n-mcp`](https://www.npmjs.com/package/n8n-mcp) so an MCP-capable client (Claude Desktop, Cursor, Claude Code) can read/write your n8n instance directly. See `00-Overview/Tech-Stack.md` for where to record your instance details, and `05-Prompts/Agent-System-Prompt.md` for the prompt to give the agent.
3. **Fill in your skill sources**: each note in `01-Skills/` has a `source_repo` frontmatter field. If you have the original GitHub skill repo(s) this vault is based on, paste the URL(s) in and refresh the "Key rules / gotchas" sections against the authoritative source — the shipped content is a solid working reference but isn't a verbatim copy of any specific repo.
4. **Give the agent a problem case.** It should create a request note, design note, JSON file, and log entry per the loop above.

## Conventions

- **Atomic notes, one concept per file.** Skills, patterns, requests, and workflows are all separate notes linked with `[[wikilinks]]`.
- **Frontmatter is the data layer.** Every note has a `type` field; Dataview queries in `_Home.md` and `Skill-Index.md` key off it.
- **Design notes stay current-state-only.** All history (builds, fixes, errors) goes into `04-Logs/`, kept as separate files by kind so the agent never has to re-read a bloated changelog just to check a workflow's current design.
- **Naming**: workflow requests are `WR-<date>-<seq>`, built workflows are `WF-<date>-<seq>`, matching JSON filenames.

## Security / privacy note before sharing your filled-in copy

If you publish your own working copy of this vault (not the template), scrub before pushing to GitHub:
- Any real credential IDs, channel IDs, webhook URLs, or API keys accidentally left in `03-Generated-Workflows/JSON/*.json` (this template uses `REPLACE_WITH_*` placeholders — keep that pattern).
- Any personal/business data referenced in problem statements or design notes.
- Your actual `n8n` instance URL if it's non-public.

## License

MIT — use, fork, and adapt freely for your own n8n agent brain.
