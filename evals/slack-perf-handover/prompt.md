---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

humanize this before I post it in #ops-sweden. keep the slack formatting

Hi! :wave:  The atlas-portal performance tests are all grown up and ready to move in with you :package::house:
Kim has been involved in this pilot, so he is probably already up to date on all the important parts! :crown:

What they do: every Monday at 02:17 they deploy main to the perf environment, then run smoke tests, benchmarks for 8 ERP and customer portal journeys, and a load test.
Nothing has failed so far: the app handles 2.6 times production’s busiest hour with p95 at about 0.6 s :muscle:

Where to look:
• Dashboard: <https://grafana.example.com/d/perf-test-results|grafana.example.com/d/perf-test-results>
• Perf env:<https://grannly-performance-staging.example.com/erp|grannly-performance-staging.example.com/erp>
• How to run, add or change a test: tests/perf/README.md
• Full pilot report: <https://jira.example.com/browse/PROJ-1042|PROJ-1042>

They’re yours now :gift: Add tests, remove some, change the limits or the schedule, whatever suits you!
Questions about the performance-node tool itself go to <#C0EXAMPLE01|testing-help> from now on as we will be taking over this central tooling from the Meridian consultants in the near future.

