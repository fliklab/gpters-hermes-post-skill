# Topic Selection and Folder Scope Notes

Session-derived guidance for Hermes GPTERS case-study writing.

## User-confirmed workflow expectations

- Before drafting a DEVLOG or article, propose 3–5 topic/project candidates and ask the user to confirm one.
- Include a recommendation, but do not silently choose unless the user explicitly asks the agent to choose.
- Candidate selection should consider:
  - clearest before/after impact,
  - reproducibility for GPTERS readers,
  - how well Hermes-native features are demonstrated (`memory`, `skills`, `cron`, `session_search`, gateway, tool use),
  - story value from friction/iteration,
  - privacy safety.

## When no project folder is specified

A project folder is not required for all Hermes case studies.

If the user does not specify a folder or exact topic:

1. Browse recent sessions first with `session_search()` and no query.
2. Identify promising recent themes.
3. Use targeted `session_search(query=...)` calls to gather more evidence for each promising theme.
4. Recommend 3–5 topic candidates from recent Hermes activity.
5. Ask the user to confirm before creating the DEVLOG or full article.

## Folder usage rule

- No folder needed: Telegram coaching, cron follow-up, memory/skill usage, gateway operations, personal workflow, research, or conversation-only practice.
- Folder recommended: coding automation, GitHub PR/issue work, generated documents, website/app changes, scripts, notebooks.
- Folder required before making code/file claims: if the post claims Hermes modified code, created artifacts, ran tests, shipped a PR, or changed a repository, inspect the relevant folder/Git history first.
