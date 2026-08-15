---
type: skill
skill_id: n8n-node-configuration
category: Core / Node Building
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [every node type, resource/operation pattern, credentials setup]
created: 2026-08-15
tags: [skill, node-configuration, core]
---

# n8n Node Configuration

## What this skill covers
- The universal "Resource + Operation" pattern most app nodes follow (e.g. Google Sheets → Resource: Sheet, Operation: Append)
- Correctly wiring node **credentials** (OAuth2 vs API key vs generic auth) and which credential type a given node expects
- Node versioning (`typeVersion`) — newer node versions can have different parameter shapes; JSON generated must match the target n8n version
- Connections structure in workflow JSON: `main` output index matters for IF/Switch branching

## When the agent should load this skill
- Every workflow-building task — this is baseline knowledge for assembling correct node JSON, especially resource/operation selection and credential wiring

## Key rules / gotchas
- Always set `typeVersion` explicitly and match it to the n8n version the user's instance runs (check `00-Overview/Tech-Stack.md`); mismatched versions cause "node needs to be upgraded" warnings or silent parameter loss.
- IF/Switch nodes route via output index (0 = true/first branch) — when generating JSON by hand, connections must point to the correct output index or logic silently inverts.
- Credential objects in workflow JSON only ever contain an `id`/name reference, never raw secrets — see [[13-n8n-validation-expert]] pre-export check.
- Not every "Resource" exposes every "Operation" for every auth type (e.g. some Google Sheets operations need OAuth2, not service account) — verify against the target app's actual capability, don't assume symmetry.

## Related skills
- [[13-n8n-validation-expert]]
- [[07-n8n-expression-syntax]]

## Related workflow patterns
- All patterns depend on this skill for correctness.
