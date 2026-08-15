---
type: skill
skill_id: n8n-subworkflows
category: Architecture
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Execute Workflow node, Execute Sub-workflow Trigger, modular design]
created: 2026-08-15
tags: [skill, architecture, subworkflows]
---

# n8n Subworkflows

## What this skill covers
- Breaking a large workflow into reusable subworkflows via `Execute Workflow` (caller) + `Execute Sub-workflow Trigger` (callee)
- Passing data in/out of subworkflows cleanly (input schema on the trigger, return items from the sub-flow)
- When to modularize: repeated logic across workflows, or a single workflow growing past ~15-20 nodes and hard to reason about

## When the agent should load this skill
- Request maps to a multi-stage pipeline (e.g. "ingest → validate → enrich → notify") where stages are reusable
- An existing generated workflow is getting large/complex and should be refactored — check [[03-Generated-Workflows]] for candidates

## Key rules / gotchas
- Subworkflows run as a **separate execution** by default — this has cost/logging implications (each shows as its own execution in history) and slightly higher latency than inline logic.
- Data passed to a subworkflow must match what its `Execute Sub-workflow Trigger` expects; mismatched shapes fail silently as empty/undefined fields, not hard errors — pair with [[13-n8n-validation-expert]].
- Prefer subworkflows over copy-pasting node chains across multiple workflows — keeps [[04-Logs]] updates centralized to one place when logic changes.
- Name subworkflows clearly and store them in the same generated-workflows convention so the agent can find and reuse them (`WF-<purpose>-sub`).

## Related skills
- [[14-n8n-workflow-pattern]]
- [[06-n8n-error-handling]] (errors in subworkflows must propagate or be caught explicitly)

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-Modular-Pipeline]]
