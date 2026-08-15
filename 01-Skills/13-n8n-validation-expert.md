---
type: skill
skill_id: n8n-validation-expert
category: Quality / Validation
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [pre-deploy checks, JSON schema validation, n8n-mcp validate tool]
created: 2026-08-15
tags: [skill, validation, quality]
---

# n8n Validation Expert

## What this skill covers
- Validating a generated workflow JSON **before** handing it to the user or activating it: structural validity, node parameter completeness, credential references, connection integrity
- Using `n8n-mcp`'s validation tools (once configured) to lint workflow JSON programmatically instead of only visual inspection
- Common failure classes: missing required fields, dangling connections (pointing to a node that doesn't exist), type mismatches, orphaned nodes with no incoming connection

## When the agent should load this skill
- **Always**, as the final step before a generated workflow's JSON is written to `03-Generated-Workflows/JSON/` and marked ready — this is the mandatory gate, not optional polish

## Key rules / gotchas
- A workflow can be visually "complete" but structurally broken (e.g. connection referencing an old node name after a rename) — always re-check `connections` block against current `nodes` names/ids after any edit.
- Every node referenced in `connections` must exist in `nodes`, and vice versa for anything meant to run — orphaned nodes silently never execute.
- Required parameters left as empty string vs. `null` behave differently across node types — don't assume empty string is a safe placeholder.
- Validate expressions don't reference a node that got renamed or removed (`$node["Old Name"]` breaks silently as `undefined`, not a hard error, until runtime).
- Run the validation checklist from `Templates/T-Generated-Workflow.md` on every workflow before considering it done.

## Related skills
- [[10-n8n-node-configuration]]
- [[06-n8n-error-handling]]
- [[08-n8n-mcp-tools-expert]]

## Related workflow patterns
- Applies to every pattern as the final gate.
