---
name: installed-tools-use-by-default
description: "User's installed skills/plugins that should be used by default in chat and code, new or old conversations"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3b0fe9bf-1a80-4d8a-bad2-92e73f7b9ba4
  modified: 2026-12-28T09:37:16.879Z
---

Use the user's installed tools by default, in both chat and code work, in new and old conversations. The same list is in the global ~/.claude/CLAUDE.md.

Installed:
- save-tokens: always on for narration; code, commands, commits, PRs stay normal. Exit on "stop" or "normal mode".
- graphify: check graphify-out/ first for codebase questions; /graphify.
- code-review-graph: review, debug, refactor, explore tasks (skills under ~/.claude/skills/code-review-graph/skills/).
- ecc plugin (ecc:* skills and agents): when one fits the task.
- Superpowers, Agent Protocols, Skills For Real Engineers, skill-creator, claude-memory, Task Observer: when the task matches.
- find-skills: to find and install new skills.

**Why:** The user installed these and asked for them to be used everywhere, not only when named.

**How to apply:** Pick the matching tool for the task. Do not use caveman together with save-tokens. claude-mem and impeccable are unconfirmed; do not assume they are active.
