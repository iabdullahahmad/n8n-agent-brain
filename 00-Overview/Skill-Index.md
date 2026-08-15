---
type: doc
created: 2026-08-15
tags: [overview, index]
---

# Skill Index

All 15 skills live in `01-Skills/`. This table is the quick-scan router — the agent should check this before deep-loading any individual skill note.

```dataview
TABLE category, skill_id
FROM "01-Skills"
SORT skill_id ASC
```

| # | Skill | Category | Load when... |
|---|---|---|---|
| 1 | [[01-n8n-agents]] | AI/Agents | LLM should decide the action dynamically |
| 2 | [[02-n8n-binary-and-data]] | Data | Files, images, PDFs, attachments involved |
| 3 | [[03-n8n-code-javascript]] | Code | Custom logic beyond expressions, default code language |
| 4 | [[04-n8n-code-python]] | Code | Python explicitly required/preferred |
| 5 | [[05-n8n-code-tool]] | AI/Agents | Custom callable tool for an AI Agent |
| 6 | [[06-n8n-error-handling]] | Reliability | Always — baseline for any real workflow |
| 7 | [[07-n8n-expression-syntax]] | Core | Almost always — field mapping/referencing data |
| 8 | [[08-n8n-mcp-tools-expert]] | MCP | Workflow exposed to/calls MCP servers |
| 9 | [[09-n8n-multi-instance]] | Infra | High-volume/production scaling questions |
| 10 | [[10-n8n-node-configuration]] | Core | Always — resource/operation/credential wiring |
| 11 | [[11-n8n-self-hosting]] | Infra | Deployment/instance setup questions |
| 12 | [[12-n8n-subworkflows]] | Architecture | Multi-stage or reusable pipeline logic |
| 13 | [[13-n8n-validation-expert]] | Quality | Always — final gate before shipping any workflow |
| 14 | [[14-n8n-workflow-pattern]] | Architecture | Start of every design — pick the right shape |
| 15 | [[15-using-n8n-mcp-skills]] | Meta | Always first — routes to the rest |

## Note on sources
Skill content here is a working reference built from n8n's documented behavior and the skill names provided. If you have the actual GitHub skill repo(s), paste the URL(s) into each note's `source_repo` frontmatter field and update the "Key rules / gotchas" sections with anything more specific/authoritative from the original source.
