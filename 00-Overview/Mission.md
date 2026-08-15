---
type: doc
created: 2026-08-15
tags: [overview]
---

# Mission

This vault is the **brain for an n8n AI agent**. The user (HMA) gives the agent a **problem case** in plain language; the agent is responsible for:

1. Reading this vault to understand the 15 n8n skills, past patterns, and past generated workflows.
2. Designing a workflow to solve the problem.
3. Producing a working **workflow JSON file** (`03-Generated-Workflows/JSON/`).
4. Validating it before calling it done.
5. Logging what it did in a **separate log file** — never bloating the workflow note itself with history, to keep context/token usage ("charge") low on future reads.

## Who does what
- **User**: gives the problem statement. Does not need to know n8n internals.
- **Agent**: owns skill selection, design, JSON generation, validation, and logging.
- **Vault**: is the agent's long-term memory — skills, reusable patterns, and a record of everything built so far, so the agent doesn't redesign from scratch every time.

## Never do unsupervised
- Never activate a workflow that touches payments, deletions, or sends external communications (email/SMS/DM) without the user's explicit go-ahead on that specific workflow.
- Never hardcode credentials/secrets into workflow JSON — always reference n8n's credential store by ID.
- Never overwrite an existing generated workflow's JSON file in place — bump `version` in frontmatter and save as a new file, keep history in the log.
