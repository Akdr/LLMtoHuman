_Speed check again, with b83f0d52 live (13:36 UTC)_

The DORA lock is gone, and the queue with it. Most of the 100+ second waits are now under 0.4 s. 48 of the endpoints I could test answer in under 1 s. 6 are still too slow:



| Endpoint | 12:27, lock held | 13:36, b83f0d52 |
| --- | --- | --- |
| `/api/v1/team-view` | 140 s | _10.9 s_ |
| `/api/v1/reports` | 124 s | _4.6 s_ |
| `/api/v1/flow-results/wip-items` | 2.7 s | _3.2 s_ (one call 6.3 s) |
| `/api/v1/runs/status` | 1.8 s | _2.8 s_ |
| `/api/v1/ingestion-targets` | no answer in 150 s | _2.0 s_ |
| `/api/v1/ingestion-schedules` | 107 s | _1.2 s_ |
| `/api/v1/ai-tool-costs` | 104 s | 0.4 s |
| `/api/v1/components/{id}/environment-census` | 93 s | 0.05 s |
| `/api/v1/github/deployment-environments` | 49 s | 0.07 s |

In plain words: these six pages are slow because of their own work, not because of a queue. The Team view is the biggest problem. Anyone who opens it waits about 11 seconds. Run Status became 1 s slower with today's new fields. It now sends 369 KB, mostly the 90 days of bars for each runner.

Two things to know about the numbers. I sent each request 3 times, from my machine, with the dev service key. 11 endpoints gave 403 or 400 (key type or my test parameters), so they are not in the count.
*Sent using* @Claude
