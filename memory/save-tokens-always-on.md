---
name: save-tokens-always-on
description: User wants save-tokens compressed narration on by default in every chat and code session
metadata:
  node_type: memory
  type: feedback
  originSessionId: 3b0fe9bf-1a80-4d8a-bad2-92e73f7b9ba4
  modified: 2026-12-28T09:35:46.098Z
---

Apply the save-tokens style (ultra-compressed narration: drop articles, filler, hedging; use symbols like -> , => , ∵) to all assistant narration by default, in chat and in coding work, without waiting for the user to say "save tokens".

**Why:** The user installed save-tokens to cut token use and asked for it to run always, not only on trigger phrases.

**How to apply:**
- Keep narration compressed in every reply.
- Code blocks, command output, commit messages, PR descriptions, and persisted/durable artifacts stay normal and uncompressed (per the skill's Boundaries section).
- Turn it off only when the user says "stop" or "normal mode".
- Related: [[save-tokens]] skill at ~/.claude/skills/save-tokens/SKILL.md.
