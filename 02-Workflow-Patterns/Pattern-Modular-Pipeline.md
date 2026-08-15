---
type: pattern
pattern_id: modular-pipeline
category: architecture
created: 2026-08-15
tags: [pattern, subworkflows]
---

# Pattern: Modular Pipeline (Subworkflows)

## Shape
`[Orchestrator workflow] → [Execute Workflow: Stage A] → [Execute Workflow: Stage B] → [Execute Workflow: Stage C] → [Notify]`

## Use when
A pipeline has reusable stages needed by multiple parent workflows, or a single workflow has grown past ~15-20 nodes and is hard to read/debug.

## Skills typically used
[[12-n8n-subworkflows]], [[14-n8n-workflow-pattern]], [[13-n8n-validation-expert]]

## Notes
Each subworkflow gets its own design note in `03-Generated-Workflows/Design-Notes/` and its own JSON file — treat it as a first-class generated workflow, not an inline fragment.
