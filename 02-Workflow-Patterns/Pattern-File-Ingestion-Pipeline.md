---
type: pattern
pattern_id: file-ingestion-pipeline
category: data
created: 2026-08-15
tags: [pattern, data]
---

# Pattern: File Ingestion Pipeline

## Shape
`[Trigger: Webhook/Email/Watch Folder] → [Extract binary] → [Parse/Convert] → [Split in Batches if multi-file] → [Store/Process] → [Notify]`

## Use when
Handling uploaded files, email attachments, or scheduled pulls of documents/images that need parsing or storage.

## Skills typically used
[[02-n8n-binary-and-data]], [[14-n8n-workflow-pattern]], [[06-n8n-error-handling]], [[13-n8n-validation-expert]]

## Notes
Confirm the binary property name is consistent across the whole chain; verify file-size limits against the target n8n instance (Cloud vs self-hosted, see [[11-n8n-self-hosting]]).
