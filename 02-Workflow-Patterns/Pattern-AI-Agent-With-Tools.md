---
type: pattern
pattern_id: ai-agent-with-tools
category: ai
created: 2026-08-15
tags: [pattern, agents]
---

# Pattern: AI Agent With Tools

## Shape
`[Trigger] → [AI Agent node] ⇄ [Chat Model] + [Memory] + [Tool(s): Code Tool / HTTP Tool / MCP Client Tool] → [Output handling]`

## Use when
The decision of *which action to take* should be made dynamically by an LLM rather than fixed branching logic — e.g. a support-ticket triage agent, a research assistant that picks which API to query.

## Skills typically used
[[01-n8n-agents]], [[05-n8n-code-tool]], [[08-n8n-mcp-tools-expert]], [[06-n8n-error-handling]] (bound loops/retries), [[13-n8n-validation-expert]]

## Notes
Always set a max iteration/turn limit on the agent to prevent runaway tool-call loops and cost. Log every tool call the agent makes to `04-Logs` for auditability.
