:clapper: New Claude Code plugin: info-video

Turns a merged PR into a narrated walkthrough video: it reads the PR and ticket, clicks through the real app, adds title cards and a voiceover. You get one mp4, ready for Slack or the weekly share.

• Not just repos with Playwright: I did get it to work on repos without it too (as seen in the video below), but YMMV
• Asks before installing anything, once per machine (~1.4 GB of voice and browser tooling)
• Fully local: no API keys, no cloud, and it refuses to record anything but a local environment (no staging or prod)

Install:
`/plugin marketplace add northwind-dev/claude-marketplace`
`/plugin install info-video@northwind-marketplace`
(The first line is only needed once.)

Use: `/info-video:generate [PR] [ticket or link] [steering]`. Every part is optional, in any order.
e.g. `/info-video:generate 1234 PROJ-567 focus on the new filter`
Give it nothing and it offers recent merged PRs to pick from.

Happy filming! :movie_camera:
