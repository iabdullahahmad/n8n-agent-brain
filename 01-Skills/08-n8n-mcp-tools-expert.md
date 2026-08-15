---
type: skill
skill_id: n8n-mcp-tools-expert
category: MCP / Integration
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [MCP Client Trigger, MCP Client Tool node, n8n-mcp server itself]
created: 2026-08-15
tags: [skill, mcp]
---

# n8n MCP Tools Expert

## What this skill covers
- Using n8n's **MCP Client** nodes to let an n8n Agent call external MCP servers as tools
- Using n8n **as an MCP server** (exposing workflows as callable MCP tools to Claude/other MCP clients) — this is what the `n8n-mcp` npm package (installed earlier) enables
- Auth/connection patterns for MCP servers inside n8n credentials

## When the agent should load this skill
- Request mentions: "expose this workflow to Claude", "let the agent call n8n directly", "MCP server/tool", or building agent workflows that need external MCP-provided tools (filesystem, other SaaS MCP servers)

## Key rules / gotchas
- The `n8n-mcp` package (see `05-Prompts/Agent-System-Prompt.md`) is what lets an outside AI agent (this Claude instance) create/read/update n8n workflows via MCP — distinct from n8n's *internal* MCP Client node, which lets a workflow's own AI Agent call *other* MCP servers. Don't conflate the two directions.
- When n8n workflows are exposed as MCP tools, treat their tool descriptions with the same care as [[05-n8n-code-tool]] — an external LLM client is choosing when to call them.
- Credentials for MCP servers should never be hardcoded in workflow JSON — always reference n8n's credential store by ID.
- See [[15-using-n8n-mcp-skills]] for the meta-skill on using MCP tooling to build workflows itself.

## Related skills
- [[15-using-n8n-mcp-skills]]
- [[01-n8n-agents]]
- [[03-Security-and-Guardrails]] equivalent → see `00-Overview/Mission.md` "never do unsupervised" list

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-MCP-Exposed-Workflow]]
