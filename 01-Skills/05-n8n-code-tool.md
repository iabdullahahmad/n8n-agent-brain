---
type: skill
skill_id: n8n-code-tool
category: AI / Agents
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Code Tool node, AI Agent custom tools]
created: 2026-08-15
tags: [skill, code, agents, tools]
---

# n8n Code Tool

## What this skill covers
- Exposing a Code node as a callable **Tool** for an AI Agent (distinct from a plain Code node in a linear flow)
- Defining the tool's input schema so the Agent knows what arguments to pass
- Returning tool output in a format the Agent can reason over (short, structured strings/JSON — not huge blobs)

## When the agent should load this skill
- Building an [[01-n8n-agents]] workflow where the agent needs a custom capability not covered by existing app nodes (e.g. custom calculation, internal API call with bespoke logic)

## Key rules / gotchas
- The tool's `name` and `description` fields are what the LLM sees to decide whether to call it — write these as if documenting an API for another model, not for a human reading the canvas.
- Keep the input schema minimal: extra optional params increase the chance the agent fills them incorrectly.
- Tool output should be concise; dumping large JSON back to the agent burns context and can cause it to hallucinate over irrelevant fields.
- Errors inside a Code Tool should return a clear string error rather than crash the whole agent turn — let the agent decide whether to retry or report failure.

## Related skills
- [[01-n8n-agents]]
- [[03-n8n-code-javascript]]
- [[13-n8n-validation-expert]]

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-AI-Agent-With-Tools]]
