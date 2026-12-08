> Here is a short guide to the Claude limits. A few of you asked about them, so here is everything in one place
*How to see your usage*
Type /usage in Claude Code or Claude Desktop. It shows how much of each limit you have used and when each limit resets.

*The limits on Shared Services:*
• Generally its $500 dollar and the information below this is for the Product & Engineering plan. 
• Shared services have a monthly limit, not a 5h or weekly limit. 
*The limits on Product & Engineering:*
• 5-hour limit: it covers all models and resets by itself 5 hours after it starts. `/usage` shows the time.
Ps. If you ping it with a “Hi” at 07:00, you will get a new 5h session at 12, instead of 5h after your first work-prompt Ds.
• Weekly, all models: everything you do counts here, Fable too.
• Weekly, Fable: an extra cap for Fable only. Fable use counts on both weekly bars.
*When Claude stops you*
Check /usage first and find which limit is full. Usually it is the 5-hour limit, not the weekly one. Then you only have to wait for the reset. You can apply for more weekly usage through your manager and Robin. <https://slack.example.com/archives/C0EXAMPLE03/p1700000000000001?thread_ts=1700000000.000001&cid=C0EXAMPLE03|Read how to apply here>.

*“Your monthly spend limit is set to 0"*
This message does not mean that your month is used up. The spend limit is the extra money you can spend past your subscription, on the 5-hour and the weekly limit together. Ours is set to 0, so Claude stops when a limit is full. Your plan is a subscription: we pay $100 a month and you can use it as much as you can. Shared Services pays per token instead.

*Resets*
In Claude Desktop, `/usage` lists your free resets and when they expire. There are two kinds:
• Full reset: resets your whole weekly limit. Use it only when your weekly limit is at 100%. At that point it gives you back about $3k worth of tokens. If you use it earlier, you lose part of that value.
• Fable reset: refills your 5-hour limit and your Fable cap, and gives back what Fable used on your weekly limit. It does not reset the whole week.
*Skip Fable*
You do not need Fable. Opus and Sonnet are good enough for 99% of what we do at Northwind, and Fable burns through tokens fast. Pick Opus or Sonnet and your limits last much longer.

*Your own numbers*
See your own usage on the <https://engineering-snapshot.dev-eu.example.com/me|engineering dashboard>.

Questions? Ping us in <#C0EXAMPLE03|devtools-help>!
Forwarded message from Noa Hellström (https://slack.example.com/archives/C0EXAMPLE03/p1700000000000001?thread_ts=1700000000.000001&cid=C0EXAMPLE03): You need to ask your closest manager with budget responsebilites, and that person needs to ask Robin. When we see the approval from Robin and also know how much it has been approved to increase!

*What it costs:*
Your Claude seat costs $25 a week ($100 a month). Usage above the seat is billed per use at standard API rates: <https://platform.claude.com/docs/en/about-claude/pricing>

Before you ask, check how far extra money would go for you: <https://engineering-snapshot.dev-eu.example.com/me>
The page uses your usage from the last 28 days. The result is different for each person. For me, $100 extra covers about 2 days of usage. The seat covers 30 days for the same amount. — use slack_read_thread or slack_read_channel to read it in context
