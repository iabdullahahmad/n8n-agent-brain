---
type: skill
skill_id: n8n-workflow-pattern
category: Architecture
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [overall workflow shape/design, canvas conventions]
created: 2026-08-15
tags: [skill, architecture, patterns]
---

# n8n Workflow Pattern

## What this skill covers
- Standard shapes for common automation problems: trigger → validate → transform → act → notify
- Canvas hygiene: consistent node naming, left-to-right flow, sticky notes for complex branches
- Choosing the right trigger type: Webhook vs Schedule vs App-specific trigger vs Manual (for testing)
- Fan-out/fan-in patterns (Split in Batches, Merge) vs. single-item linear flow

## When the agent should load this skill
- At the **start** of designing any new workflow — this is the "which shape fits this problem" reference, consulted before picking individual nodes

## Key rules / gotchas
- Name every node descriptively on the canvas (not "HTTP Request1", "HTTP Request2") — this also makes `$node["..."]` expressions and `03-Generated-Workflows` design notes readable later.
- Default to the simplest shape that solves the problem; don't reach for an AI Agent ([[01-n8n-agents]]) when a Switch node covers fixed-case branching.
- For batch processing, use `Split in Batches` + loop-back connection rather than trying to process large arrays in one Code node pass — keeps memory bounded and gives per-batch error isolation.
- Every pattern should end with an explicit terminal action (notify, write, log) — don't leave a workflow dangling with no visible outcome, it makes debugging via [[04-Logs]] harder.
- Match the chosen pattern to one in `02-Workflow-Patterns/` where possible, so the vault accumulates reusable, named shapes rather than one-off designs.

## Related skills
- [[12-n8n-subworkflows]]
- [[10-n8n-node-configuration]]
- [[13-n8n-validation-expert]]

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-Trigger-Validate-Act-Notify]]
