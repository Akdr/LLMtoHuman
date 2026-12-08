---
tags: [skill-creator]
max_turns: 20
timeout_seconds: 600
allowed_tools: [Read, Glob, Grep, Skill, Write, Edit, Bash]
---

humanize this slack post, it's for #general

:dart: *New Claude Code plugin: risk-based-testing*
In the age of agentic engineering it can be a challenge to manage which tests get written and why.
The agents *love* to write a LOT of tests, not all of them always good or needed.

Introducing the :sparkles: *risk-based-testing plugin* :sparkles: 
It combines coverage, git churn, complexity, Sentry and Sonar into one risk score per file, then turns your branch into the handful of tests actually worth writing.

Two skills:
  • `/risk-based-testing:risk-rank` - "where is our riskiest untested code?"
   --> A ranked report, plus what moved since last week and why.
  • `/risk-based-testing:test-strategy --pr 1234` - "what should I test on this branch?"
   --> A short plan: what could break, at which level to test it, and (my favourite) what it deliberately won't test, and why. :no_good:

Install (30 seconds, promise):
`/plugin marketplace add northwind-dev/claude-marketplace`
`/plugin install risk-based-testing@northwind-marketplace`

:house: Fun fact: this started life as a atlas-portal-only experiment, then grew up and moved out.
So atlas-portal folks, you already have it!`/test-strategy` is right there in the repo, and the weekly risk report already runs on main. :tada:

Repo and docs: <https://github.example.com/northwind-dev/risk-based-testing|github.example.com/northwind-dev/risk-based-testing>
Try it on your next PR and tell me what it got right, and especially what it got wrong :pray:

