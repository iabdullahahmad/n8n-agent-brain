---
type: doc
created: 2026-08-15
tags: [overview]
---

# Tech Stack

Fill this in with your actual instance details — the agent should check here before assuming node `typeVersion`s or capabilities.

| Item | Value |
|---|---|
| n8n hosting | Self-hosted, reachable URL |
| n8n version | *fill in, e.g. 1.6x* |
| Database | SQLite / Postgres — *fill in* |
| Queue mode (multi-instance)? | Yes / No — *fill in* |
| MCP bridge | `n8n-mcp` (npm, installed globally) |
| N8N_API_URL | *set in MCP client config, not here — don't store URLs/keys in plaintext vault notes* |
| N8N_API_KEY | *set in MCP client config only — generate at Settings → n8n API* |
| Primary code node language | JavaScript (default) — see [[03-n8n-code-javascript]] |
| Default error notification channel | *fill in (Slack/Email/Telegram)* |

## MCP connection (agent → your instance, direct)
`n8n-mcp` connects an external MCP client (Claude Desktop, Cursor, Claude Code) straight to your self-hosted instance's REST API, letting the agent list nodes, query schemas, and **create/activate workflows directly** — no manual JSON import needed on this path. Config goes in the MCP client's own config file (e.g. `claude_desktop_config.json`), never in this vault:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "N8N_API_URL": "https://your-n8n-domain.com",
        "N8N_API_KEY": "your-api-key"
      }
    }
  }
}
```

Get the key: **Settings → n8n API → Create an API key** (needs owner/admin role).

## Manual-import fallback
Every generated workflow also ships as a standalone `.json` file in `03-Generated-Workflows/JSON/` that imports cleanly via n8n's **Import from File** — useful when not running through an MCP-connected agent, or for reviewing before granting direct-write access. See [[08-n8n-mcp-tools-expert]] and [[../05-Prompts/Agent-System-Prompt]].
