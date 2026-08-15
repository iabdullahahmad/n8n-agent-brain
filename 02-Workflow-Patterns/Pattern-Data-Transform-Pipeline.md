---
type: pattern
pattern_id: data-transform-pipeline
category: data
created: 2026-08-15
tags: [pattern, data]
---

# Pattern: Data Transform Pipeline

## Shape
`[Trigger] → [Fetch data (HTTP/DB/Sheet)] → [Code node: transform] → [Validate shape] → [Write to destination]`

## Use when
ETL-style tasks: pulling data from one system, reshaping it, loading into another (Sheets → DB, API → CRM, CSV → Notion).

## Skills typically used
[[03-n8n-code-javascript]] or [[04-n8n-code-python]], [[07-n8n-expression-syntax]], [[13-n8n-validation-expert]]

## Notes
Prefer expressions for single-field mapping; escalate to Code node only once transform logic needs loops/conditionals across the whole item set.
