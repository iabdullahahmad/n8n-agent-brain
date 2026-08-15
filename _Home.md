---
type: doc
tags: [home]
---

# n8n Agent Brain

Vault for an AI agent that turns plain-language problem cases into working n8n workflows.

Start here: [[00-Overview/Mission]] · [[00-Overview/How-The-Agent-Works]] · [[00-Overview/Skill-Index]] · [[05-Prompts/Agent-System-Prompt]]

## All skills (15)
```dataview
TABLE category
FROM "01-Skills"
SORT skill_id ASC
```

## Reusable workflow patterns
```dataview
TABLE category
FROM "02-Workflow-Patterns"
SORT pattern_id ASC
```

## Active / open requests
```dataview
TABLE status, priority, created
FROM "03-Generated-Workflows/Design-Notes"
WHERE type = "workflow-request" AND status != "completed"
SORT created DESC
```

## Generated workflows
```dataview
TABLE status, version, node_count, updated
FROM "03-Generated-Workflows/Design-Notes"
WHERE type = "generated-workflow"
SORT updated DESC
```

## Recent log activity
See raw files (Dataview can't easily excerpt append-only logs):
- [[04-Logs/Workflow-Updates]]
- [[04-Logs/Errors]]
- [[04-Logs/Skill-Updates]]

## Folder map
| Folder | Purpose |
|---|---|
| `00-Overview/` | Mission, how the agent works, tech stack, skill index |
| `01-Skills/` | The 15 n8n skills, one note each |
| `02-Workflow-Patterns/` | Reusable named workflow shapes |
| `03-Generated-Workflows/Design-Notes/` | Current-state design notes (requests + built workflows) |
| `03-Generated-Workflows/JSON/` | The actual importable `.json` workflow files |
| `04-Logs/` | Separate append-only logs (workflow updates, errors, skill updates) |
| `05-Prompts/` | System prompt(s) for the agent operating this vault |
| `Templates/` | Note templates the agent fills in every time |
