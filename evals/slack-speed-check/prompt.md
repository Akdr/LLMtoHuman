---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

humanize this status update for #gaugely

_Speed check against the new 1 s rule (dev, 12:27–12:43 UTC)_

I called 65 API endpoints, 3 times each. 54 answered in under 0.3 s. 11 were slower than 1 s:



| Endpoint | Typical time |
| --- | --- |
| `/api/v1/ingestion-targets` | no answer in 150 s |
| `/api/v1/team-view` | 140 s |
| `/api/v1/reports` | 124 s |
| `/api/v1/ingestion-schedules` | 107 s |
| `/api/v1/ai-tool-costs` | 104 s |
| `/api/v1/ingestion-schedules/{id}` | 98 s |
| `/api/v1/components/{id}/environment-census` | 93 s |
| `/api/v1/github/deployment-environments` | 49 s |
| `/api/v1/flow-results/wip-items` | 2.7 s |
| `/api/v1/runs/status` | 1.8 s |
| `/api/v1/flow-results/epics` | 1.4 s (one call took 8 s) |

What this means: the very slow calls are not doing heavy work. They are waiting in a queue. While they were slow, the backend used almost no CPU. At 11:37 the same schedules call took about 1 s.

My best guess is the Job `gaugely-facts-recompute-1201b`. It started at 11:18 UTC and finished its work at 11:57, but its pod is still running. If it still holds the database rows open, every page that needs those rows waits for it. I cannot prove this without database access.

Who started that Job? If it can stop, I will run the check again and post the new numbers.

The last three rows are real slow spots, not waiting. They need their own fix.
*Sent using* @Claude

