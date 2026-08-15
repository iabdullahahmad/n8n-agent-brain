---
type: pattern
pattern_id: mcp-exposed-workflow
category: mcp
created: 2026-08-15
tags: [pattern, mcp]
---

# Pattern: MCP-Exposed Workflow

## Shape
`[Execute Sub-workflow Trigger / MCP-exposed entrypoint] → [Core logic] → [Structured return]`
Exposed to external MCP clients (e.g. Claude Desktop) via `n8n-mcp`.

## Use when
The workflow itself should be callable as a **tool** by an external AI agent, not just triggered by webhook/schedule.

## Skills typically used
[[08-n8n-mcp-tools-expert]], [[15-using-n8n-mcp-skills]], [[05-n8n-code-tool]] (for the description-writing conventions), [[13-n8n-validation-expert]]

## Notes
Write the tool description as if for another model reading it cold — same discipline as [[05-n8n-code-tool]]. Never expose destructive operations (deletes, payments) as MCP tools without an explicit confirmation step.
