---
type: doc
created: 2026-08-15
tags: [overview]
---

# How The Agent Works (the loop)

This is the operational loop, expanded from [[15-using-n8n-mcp-skills]]:

```
Problem case (user)
     |
     v
[[Templates/T-Workflow-Request]]  --saved to--> 03-Generated-Workflows/Design-Notes/
     |
     v
Skill selection (scan 01-Skills/, pick only what's relevant)
     |
     v
[[Templates/T-Generated-Workflow]]  (design: nodes, triggers, error strategy)
     |
     v
Build JSON via n8n-mcp tools (query live node schemas, don't guess)
     |
     v
Validate ([[13-n8n-validation-expert]] checklist + n8n-mcp validate tool)
     |
     v
Save JSON --> 03-Generated-Workflows/JSON/WF-<id>.json
     |
     v
Log entry --> 04-Logs/Workflow-Updates.md (dated, separate file)
```

## Why logs are separate from workflow notes
Workflow notes (`03-Generated-Workflows/Design-Notes/`) should always reflect **current state only** — a clean, short reference the agent re-reads before touching that workflow again. All history (what changed, when, why, errors hit) lives in `04-Logs/`. This keeps re-reading a workflow note cheap, and keeps the audit trail complete without duplicating it everywhere.

## See also
- [[Skill-Index]] — table of all 15 skills
- [[../05-Prompts/Agent-System-Prompt]] — the prompt to load into the actual AI agent (n8n Agent node or external Claude/Cursor agent) that will operate this vault
