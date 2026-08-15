---
type: pattern
pattern_id: trigger-validate-act-notify
category: general
created: 2026-08-15
tags: [pattern]
---

# Pattern: Trigger → Validate → Act → Notify

## Shape
`[Trigger] → [Validate/Filter] → [Transform] → [Act (API/DB write)] → [Notify (Slack/Email)]`
with an [[06-n8n-error-handling|Error Trigger]] branch attached at the workflow level.

## Use when
Default shape for most single-purpose automations: form submission handling, new-record processing, scheduled reports.

## Skills typically used
[[14-n8n-workflow-pattern]], [[10-n8n-node-configuration]], [[07-n8n-expression-syntax]], [[06-n8n-error-handling]], [[13-n8n-validation-expert]]

## Notes
Keep "Validate" as an explicit IF/Filter node, not buried inside the Act step — makes bad-data paths visible and loggable separately.
