---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

humanize this before I post it in #eng pls

ugh the staging deploy is broken again. looked at it for like 20 min, it's the redis password env var, someone rotated it and didn't update the secret. i fixed it for now but we really need to stop doing this by hand lol. can someone add it to the runbook? i'm out tmrw
