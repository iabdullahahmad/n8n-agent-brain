---
type: skill
skill_id: n8n-multi-instance
category: Infrastructure
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [queue mode, multiple n8n workers, scaling, main/worker split]
created: 2026-08-15
tags: [skill, infrastructure, scaling]
---

# n8n Multi-Instance

## What this skill covers
- Running n8n in **queue mode**: separate main instance(s) + worker instance(s) via Redis-backed queue
- Scaling considerations: when a single instance is enough vs. when to split main/worker
- Environment variable parity across instances (all workers need identical env/credentials access)
- Webhook routing when multiple main instances sit behind a load balancer

## When the agent should load this skill
- Request mentions: high volume, scaling, "handle many concurrent executions", production deployment planning
- Not needed for simple single-user automations — don't over-engineer a 3-node workflow with this skill

## Key rules / gotchas
- Queue mode requires Redis; workers pull jobs from the queue — main instance(s) handle triggers/webhooks and UI only.
- All instances must share the same `N8N_ENCRYPTION_KEY` or credentials become unreadable across instances.
- Sticky sessions or a shared webhook entrypoint are needed if running multiple main instances behind a load balancer.
- Combine with [[11-n8n-self-hosting]] — multi-instance is a self-hosting-only concern (not applicable on n8n Cloud).

## Related skills
- [[11-n8n-self-hosting]]
- [[06-n8n-error-handling]] (failover behavior when a worker dies mid-execution)

## Related workflow patterns
- Infrastructure-level; not tied to a single workflow pattern.
