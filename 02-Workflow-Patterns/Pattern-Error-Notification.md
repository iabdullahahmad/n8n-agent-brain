---
type: pattern
pattern_id: error-notification
category: reliability
created: 2026-08-15
tags: [pattern, error-handling]
---

# Pattern: Error Notification Workflow

## Shape
A **separate** workflow: `[Error Trigger] → [Format error details] → [Notify (Slack/Email/Telegram)] → [Log to 04-Logs equivalent store]`
Attached to target workflows via Settings → Error Workflow.

## Use when
Every production workflow should have one attached — this is the standard safety net, built once and reused across all generated workflows.

## Skills typically used
[[06-n8n-error-handling]], [[13-n8n-validation-expert]]

## Notes
Build this once as a shared subworkflow-style utility (see [[12-n8n-subworkflows]] for the reuse pattern) rather than recreating it per workflow.
