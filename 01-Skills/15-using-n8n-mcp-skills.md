---
type: skill
skill_id: using-n8n-mcp-skills
category: Meta / Orchestration
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [how the agent should combine all 14 other skills via n8n-mcp]
created: 2026-08-15
tags: [skill, meta, orchestration]
---

# Using n8n MCP Skills (Meta-Skill)

## What this skill covers
- **How the agent decides which of the other 14 skills to load for a given problem case**, and in what order
- How to use the `n8n-mcp` MCP server's tools (list nodes, get node schema, validate workflow, create/update workflow) as the execution layer once a design is decided
- The end-to-end loop this vault is built to support: intake → design → build JSON → validate → log

## When the agent should load this skill
- **First**, for every incoming problem case — this is the router/meta-skill, read before any of the other 14

## The standard loop
1. **Intake** — capture the problem case using `Templates/T-Workflow-Request.md`, save under a new note in `03-Generated-Workflows/Design-Notes/` (or a dedicated `Requests/` area if volume grows).
2. **Skill selection** — scan `01-Skills/` and pick only the skills genuinely relevant (typically: [[14-n8n-workflow-pattern]] + [[10-n8n-node-configuration]] + [[07-n8n-expression-syntax]] as a baseline, plus specialty skills as needed). Don't load all 15 for a 3-node workflow.
3. **Design** — fill out `Templates/T-Generated-Workflow.md`: trigger, node-by-node plan, error strategy, credentials needed.
4. **Build** — use `n8n-mcp` tools to look up exact node type strings/schemas (don't hand-guess `typeVersion` or parameter names — query the live schema) and assemble the workflow JSON.
5. **Validate** — run [[13-n8n-validation-expert]]'s checklist and the `n8n-mcp` validate tool before considering it done.
6. **Save + log** — write final JSON to `03-Generated-Workflows/JSON/WF-<id>.json`, save the design note, and append a dated entry to `04-Logs/Workflow-Updates.md` (never inline long logs into the workflow note itself — keeps notes lightweight/"charged" per the user's requirement).

## Key rules / gotchas
- Never fabricate a node's parameter schema from memory if `n8n-mcp` can query it live — memory of node shapes goes stale across n8n versions.
- Keep design notes and log entries **separate files** always — design notes describe the *current* state of a workflow; logs describe the *history* of changes. Mixing them makes both harder to scan and bloats context when the agent re-reads a note.
- If a problem case is ambiguous (missing trigger type, unclear success criteria), ask one clarifying question before building — don't guess and generate a wrong workflow.

## Related skills
- All 14 other skills, routed through here.

## Related workflow patterns
- This skill governs how `02-Workflow-Patterns/` and `03-Generated-Workflows/` are used together.
