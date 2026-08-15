---
type: skill
skill_id: n8n-code-javascript
category: Code Nodes
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Code node (JavaScript), Function node legacy]
created: 2026-08-15
tags: [skill, code, javascript]
---

# n8n Code (JavaScript)

## What this skill covers
- Writing correct Code node JS: `Run Once for All Items` vs `Run Once for Each Item` modes
- Accessing `$input`, `$json`, `$binary`, `$node`, `$items()`, `$workflow`, `$now`/`$today`
- Returning the correct shape: array of `{ json: {...}, binary?: {...} }`
- Safe use of npm-free vanilla JS only (no external requires unless self-hosted with `NODE_FUNCTION_ALLOW_EXTERNAL`)

## When the agent should load this skill
- Logic is too complex for expressions alone (loops, multi-step transforms, custom parsing, calling multiple upstream nodes' data together)

## Key rules / gotchas
- Every Code node must `return` an array — returning a bare object is the #1 beginner error.
- `Run Once for Each Item` gives you a single `item`/`$json`; `Run Once for All Items` gives you `items`/`$input.all()` — mixing up the mode with the wrong data access pattern is the #2 error.
- Don't mutate `$input.all()` items in place if you still need the originals later in the same script.
- Wrap risky logic in try/catch and return a clear error field rather than throwing raw, unless you want the node to halt (see [[06-n8n-error-handling]]).
- No `fetch`/network calls from Code node on n8n Cloud by default — use HTTP Request node instead.

## Related skills
- [[07-n8n-expression-syntax]] (use expressions instead of Code for simple one-liners)
- [[02-n8n-binary-and-data]]
- [[06-n8n-error-handling]]

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-Data-Transform-Pipeline]]
