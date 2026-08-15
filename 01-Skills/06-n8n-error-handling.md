---
type: skill
skill_id: n8n-error-handling
category: Reliability
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Error Trigger, Stop and Error, node-level "Continue on Fail", retries]
created: 2026-08-15
tags: [skill, error-handling, reliability]
---

# n8n Error Handling

## What this skill covers
- Workflow-level error handling via a dedicated **Error Workflow** (Settings → Error Workflow) triggered by an **Error Trigger** node
- Node-level options: "Continue on Fail" / "Retry on Fail" with max tries + wait time
- `Stop and Error` node to deliberately fail a branch with a custom message
- Designing idempotent retries (avoid double-sending emails/payments on retry)

## When the agent should load this skill
- Every non-trivial workflow the agent generates — this is not optional; default to attaching at least a minimal error path
- Explicitly when the request mentions: reliability, alerts on failure, retries, "don't lose data if X fails"

## Key rules / gotchas
- "Continue on Fail" swallows the error silently unless you also branch on the error output — always pair it with a check, not use it alone.
- Retries with side effects (API POSTs, sending messages) must be idempotent or gated by a dedupe key — naive retries can double-execute actions.
- Error Trigger workflows run in a **separate execution context** — they cannot access the failed run's live data beyond what n8n passes in the error item (workflow name, node, error message, execution URL). Don't assume full original payload is available.
- Always log failures to [[04-Logs/Errors]] via a lightweight HTTP/webhook or the MCP write tool so failures are auditable outside n8n's own execution list.

## Related skills
- [[13-n8n-validation-expert]] (catch bad data before it errors downstream)
- [[06-n8n-error-handling]]... n/a
- [[09-n8n-multi-instance]] (failover across instances)

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-Error-Notification]]
