Hello Everyone!
:github-logo: *Dependabot alerts are now available for all repos in northwind-dev*
Until now, private repos in our org had no vulnerability scanning for dependencies unless someone turned it on by hand. That's changed:
• *New repos* get *dependency graph + Dependabot alerts* automatically, through an org configuration called _Dependency baseline_. It's free, no Advanced Security licence, no Actions minutes.
• *Existing repos* are not changed automatically. If your team wants alerts, you can enable them yourselves:
1. Open the repo →*Settings*→*Advanced Security*(left sidebar, under "Security")
2. *Dependency graph*→ Enable
3. *Dependabot alerts*→ Enable
4. Optional:*Dependabot security updates*→ Enable if you want Dependabot to open fix PRs automatically. Off by default so nobody gets surprise PRs.
Alerts show up under the repo's *Security* tab. Expect a batch of alerts on older repos the first time; GitHub's preset rule already auto-dismisses low-impact dev-only ones.
If you'd rather I apply the org configuration to all of your team's repos in one go, drop me a message with the repo list or team name. Questions in the thread. :thread:
