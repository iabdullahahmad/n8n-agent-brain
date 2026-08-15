---
type: skill
skill_id: n8n-binary-and-data
category: Data Handling
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [binary data, files, HTTP Request, Read/Write Files, images, PDFs]
created: 2026-08-15
tags: [skill, data]
---

# n8n Binary & Data

## What this skill covers
- Handling binary data (files, images, PDFs, audio) as it moves between nodes
- Converting between binary and base64/JSON representations
- Multi-file handling (multiple binary properties on one item vs. one item per file)
- Reading/writing files locally vs. streaming to cloud storage

## When the agent should load this skill
- Workflow touches file uploads/downloads, email attachments, image/PDF generation, or any HTTP Request returning non-JSON content

## Key rules / gotchas
- Binary data lives under a separate `binary` key per item, keyed by property name (default `data`) — always confirm the property name matches what the next node expects.
- Large files can blow memory on self-hosted n8n; prefer streaming or chunked processing for anything over a few MB.
- `Move Binary Data` node converts binary <-> JSON (base64) — needed before sending binary through nodes that only accept JSON (e.g. some AI nodes).
- When merging items that carry binary data, verify the merge mode preserves the binary key — naive merges can drop it.

## Related skills
- [[03-n8n-code-javascript]] (manual binary manipulation in Code node)
- [[07-n8n-expression-syntax]] (referencing `$binary` in expressions)

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-File-Ingestion-Pipeline]]
