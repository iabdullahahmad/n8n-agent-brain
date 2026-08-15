---
type: skill
skill_id: n8n-agents
category: AI / Agents
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [AI Agent node, Tools Agent, Conversational Agent, LangChain nodes]
created: 2026-08-15
tags: [skill, agents]
---

# n8n Agents

## What this skill covers
- Building AI Agent nodes (Tools Agent, Conversational Agent, OpenAI Functions Agent) in n8n
- Wiring Chat Models, Memory, and Tools into an Agent node
- Choosing agent type based on use case (single-turn tool use vs. multi-turn chat vs. structured output)
- System prompt design for agents operating inside a workflow (vs. a standalone chatbot)

## When the agent should load this skill
- Request mentions: "AI agent", "chatbot", "assistant that can call tools", "let AI decide which action to take", "conversational memory"
- Workflow needs dynamic branching decided by an LLM rather than fixed IF/Switch logic

## Key rules / gotchas
- An Agent node's Tools must each have a clear, distinct `name` and `description` — vague descriptions cause the agent to pick the wrong tool.
- Memory nodes (Window Buffer Memory, Postgres/Redis memory) must be scoped correctly per session key, or conversations bleed across users.
- Keep the system prompt short and directive; long prompts increase token cost per turn without improving tool selection.
- Prefer structured output parsers when the agent's output feeds into another node (avoids parsing free text downstream).

## Related skills
- [[15-using-n8n-mcp-skills]] (agent calling n8n itself via MCP tools)
- [[08-n8n-mcp-tools-expert]]
- [[06-n8n-error-handling]] (agents can loop/retry indefinitely without limits)

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-AI-Agent-With-Tools]]
