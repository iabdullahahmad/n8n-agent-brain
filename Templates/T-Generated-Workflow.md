---
type: generated-workflow
workflow_id: WF-{{date}}-XX
request: "[[WR-XX]]"
status: draft
version: 1
json_file: 03-Generated-Workflows/JSON/WF-{{date}}-XX.json
node_count:
skills_used: []
created: {{date}}
updated: {{date}}
tags: [workflow]
---

# {{title}}

## Summary
One paragraph: what this workflow does end-to-end.

## Trigger
-

## Node-by-node plan
| # | Node | Type | Purpose | Notes/expressions |
|---|------|------|---------|--------------------|
| 1 | | | | |

## Error handling strategy
- (from `n8n-error-handling` skill)

## Credentials / env required
-

## Validation checklist (from `n8n-validation-expert`)
- [ ] All required fields set on every node
- [ ] Expressions reference existing upstream fields
- [ ] Error workflow / trigger attached where needed
- [ ] No hardcoded secrets in JSON
- [ ] Tested with `n8n-mcp` validate tool before hand-off

## Change history
See `04-Logs/Workflow-Updates.md` for dated entries — do not log here to keep this note lightweight.
