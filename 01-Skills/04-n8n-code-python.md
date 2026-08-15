---
type: skill
skill_id: n8n-code-python
category: Code Nodes
status: active
source_repo: "github (user-provided — paste link here)"
applies_to: [Code node (Python), self-hosted Python task runner]
created: 2026-08-15
tags: [skill, code, python]
---

# n8n Code (Python)

## What this skill covers
- Writing Code node Python (Pyodide-based on Cloud; native on self-hosted with task runners enabled)
- Differences from JS mode: `_input.all()`, `_json`, returning list of dicts
- Available stdlib subset vs. what needs `micropip`/external packages (often unavailable)

## When the agent should load this skill
- User explicitly wants Python (e.g. pandas-like data munging, numeric/statistical logic) instead of JS
- Team standard is Python for data nodes (check [[00-Overview/Mission]] for HMA's stack preference)

## Key rules / gotchas
- Pyodide sandbox (Cloud default) does NOT have full pip access — many packages (requests, pandas) are unavailable or partial; prefer JS mode for anything needing real npm/pip ecosystem access unless self-hosted with a Python task runner configured.
- Return format: a list of dicts, each optionally with a `json` key, mirroring the JS shape.
- Python mode is generally slower to start (interpreter boot) — avoid for high-frequency/low-latency nodes in a loop.
- Prefer [[03-n8n-code-javascript]] as default; only reach for Python when a stated dependency truly requires it.

## Related skills
- [[03-n8n-code-javascript]]
- [[11-n8n-self-hosting]] (needed for full Python task runner support)

## Related workflow patterns
- [[02-Workflow-Patterns/Pattern-Data-Transform-Pipeline]]
