---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

Clean up this git commit message so it reads like a person wrote it. It goes straight into git, so no Markdown.

Refactor token refresh logic to improve clarity and robustness

**Summary of changes:**
- Refined the refresh flow to improve readability and maintainability while preserving existing behavior.
- Ensured consistency with the project's coding standards and retained all existing public APIs.
- Added a cross-tab lock using the BroadcastChannel API, ensuring that only one tab refreshes the token at a time.
- Avoided introducing breaking changes; no database migration is required.
- Added comprehensive test coverage (4 unit tests, 1 Playwright test) to verify correctness.
- Addressed reviewer feedback.

This change fixes AUTH-212, where two tabs refreshing at the same moment logged the user out.
