---
type: skill
skill_id: n8n-expression-syntax
category: Core / Expressions
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [every node's parameter fields, {{ }} expressions]
created: 2026-08-15
tags: [skill, expressions, core]
---

# n8n Expression Syntax

## What this skill covers
- `{{ }}` expression syntax used inside any node parameter
- Core references: `$json`, `$node["Name"].json`, `$input.item.json`, `$items()`, `$now`, `$today`, `$workflow`, `$execution`
- Built-in helper functions (luxon-based date methods, string/array helpers)
- Referencing data from *any* earlier node, not just the immediately previous one

## When the agent should load this skill
- Almost every workflow — this is the most-loaded skill; use it before reaching for a full Code node when a one-liner will do

## Key rules / gotchas
- `$json` refers to the current item's data from the **immediately preceding** node; to pull from an earlier node use `$node["Node Name"].json` or `$('Node Name').item.json`.
- Node names with spaces/special chars must be quoted exactly as shown on canvas inside `$('...')`.
- Expressions run per-item; an expression that assumes a single value when the item is actually an array will silently misbehave — check upstream shape first.
- Date handling uses Luxon under the hood (`$now.plus({days: 1})`, `.toFormat(...)`) — don't assume native JS `Date` methods work identically.
- Prefer expressions over a Code node when the transform is a single field mapping — keeps the workflow readable and matches [[14-n8n-workflow-pattern]] conventions.

## Related skills
- [[03-n8n-code-javascript]] (escalate here once logic needs branching/loops)
- [[10-n8n-node-configuration]]

## Related workflow patterns
- All patterns rely on this skill implicitly.
