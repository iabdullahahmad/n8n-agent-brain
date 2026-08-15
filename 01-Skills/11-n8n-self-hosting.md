---
type: skill
skill_id: n8n-self-hosting
category: Infrastructure
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Docker, docker-compose, env vars, reverse proxy, backups]
created: 2026-08-15
tags: [skill, infrastructure, self-hosting]
---

# n8n Self-Hosting

## What this skill covers
- Deploying n8n via Docker/docker-compose, required env vars (`N8N_ENCRYPTION_KEY`, `WEBHOOK_URL`, `DB_TYPE`, etc.)
- Database choice: SQLite (default, fine for light single-user) vs Postgres (recommended for production/queue mode)
- Reverse proxy + HTTPS setup (Caddy/Nginx/Traefik) so webhooks are publicly reachable
- Backup strategy: workflows + credentials (encrypted) + execution data retention settings

## When the agent should load this skill
- Request involves setting up/maintaining the n8n instance itself, not just building a workflow inside it
- Deciding whether a feature (Python task runner, queue mode, community node install) needs self-hosting vs. is Cloud-only

## Key rules / gotchas
- `N8N_ENCRYPTION_KEY` must be backed up and reused — losing it makes all stored credentials permanently unreadable.
- `WEBHOOK_URL` must be set to the public HTTPS URL or webhook-triggered workflows won't register correctly.
- Community nodes and custom Python packages generally require self-hosting — flag this when a requested integration isn't a core node.
- Set execution data pruning (`EXECUTIONS_DATA_PRUNE`) to avoid unbounded DB growth on high-volume workflows.

## Related skills
- [[09-n8n-multi-instance]]
- [[04-n8n-code-python]]

## Related workflow patterns
- Infrastructure-level; not tied to a single workflow pattern.
