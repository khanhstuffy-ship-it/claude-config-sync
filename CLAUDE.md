# graphify
- **graphify** (`~/.claude/skills/graphify/SKILL.md`) - any input to knowledge graph. Trigger: `/graphify`
When the user types `/graphify`, use the installed graphify skill or instructions before doing anything else.

# Installed tools: use by default (chat and code, new or old conversations)
- **save-tokens** (`~/.claude/skills/save-tokens/SKILL.md`): always on. Compress narration only; code blocks, command output, commit messages, PR descriptions stay normal. Exit only on "stop" or "normal mode".
- **graphify**: for codebase questions and file relationships, check `graphify-out/` first.
- **code-review-graph** (`~/.claude/skills/code-review-graph/skills/`): for review, debugging, refactoring, and codebase exploration tasks.
- **ecc** plugin (`ecc:*` skills and agents): use when a matching ecc skill or agent fits the task.
- **Superpowers**, **Agent Protocols**, **Skills For Real Engineers**, **skill-creator**, **claude-memory**, **Task Observer**: use when the task matches them.
- **find-skills**: use to find and install new skills.
- Do not use **caveman** together with save-tokens; save-tokens is the default style.
