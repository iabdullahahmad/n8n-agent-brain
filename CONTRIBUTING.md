# Contributing

This vault is designed to grow as the agent builds more workflows. If you're extending it:

## Adding a new skill
1. Copy `Templates/T-Skill.md` into `01-Skills/16-<skill-name>.md`.
2. Fill every section — an empty "Key rules / gotchas" section is worse than no note at all, since it gives the agent false confidence.
3. Add a row to `00-Overview/Skill-Index.md`'s table.
4. Log the addition in `04-Logs/Skill-Updates.md`.

## Adding a new workflow pattern
1. Copy the shape of any file in `02-Workflow-Patterns/`.
2. Link the skills it typically uses.
3. Only add a pattern once you've actually built 2+ workflows that share the shape — avoid speculative patterns nobody's used yet.

## Submitting a built workflow back to the template
If you want to contribute a genuinely reusable workflow (not one tied to your personal accounts/data) back to a shared/public fork:
1. Scrub all credential IDs, channel/user IDs, and webhook URLs to `REPLACE_WITH_*` placeholders.
2. Strip any personal data from the design note's problem statement — generalize it.
3. Keep the design note + JSON file pair together, named consistently.

## Style
- Keep skill and pattern notes short and scannable — this vault is read by an LLM agent under context constraints, not just humans. Prefer bullet points over prose paragraphs.
- Every note needs `type` in frontmatter or Dataview queries across the vault will silently miss it.
