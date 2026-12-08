NORTHWIND ENGINEERING


Engineering Enablement Monthly
Issue #8 · December 2026


Eighth edition, and the first under a new name. Monthly updates on DevOps, DevEx and Verification
Platform work. This month: monitoring has moved to the new clusters, the SonarCloud quality gate is
required on 73 repos, the KITE template lost 15,000 lines of comments, and Stenhus's portal is on
production servers. Tell us what you'd like covered.



DevOps is now Engineering Enablement

Our team has a new name. We do central devops stuff, but we also do developer experience, AI tooling,
verification and devops/infra on the Swedish platform, so "DevOps" stopped covering it. From this issue
the newsletter is Engineering Enablement Monthly, and the Global Quality section is now Verification
Platform.

You reach us the same way as before, through the inbox channels: #platform-help, #devtools-help, #ops-sweden and the new #testing-help.



Global DevOps

reported by Ellis Sandvik

Monitoring moved to the new clusters. Test and prod Grafana now run on the v1 clusters and are
managed by Argo CD. The URLs didn't change and no data was lost. Prod moved on 4 December, all
360 alert rules came across healthy, and the old stack is gone. Each of the four new v1 clusters has its
own Loki, Mimir and Tempo stack, ready for teams as they move. NovaPM now has one Grafana for dev,
staging and prod, with 234 alert rules managed as code. Adding a Grafana org takes one line of YAML.

Retention is now set on purpose. Logs and metrics used to be kept forever. They're now kept 30 days
by default, and teams can set their own.

The Blacksmith rollout is done for Q4. We checked all 894 northwind-dev repos and 1,716 recent job
runs. Everything that isn't on Blacksmith yet is on a documented hold, a Windows or macOS job, Grannly,
or a repo with no runs in the last 30 days. We decided not to block GitHub-hosted runners. Monitoring of
the fleet and the spend continues in Q1. Grannly has its own AKS-hosted runners, with one repository on
them so far, and we're watching that before wider adoption. We also optimised workflows in Grannly,
Hostly and atlas-portal to cut unnecessary runs and runner costs.

The SonarCloud quality gate is required on 73 repos. That's up from 19, and more than 77 PRs have
already merged through it. The Grannly Way gate is retired, so all projects use Northwind Way, with 70%
coverage required on new code. Repos that need CI changes before the gate can be turned on are
planned for Q1 with their owning teams. SonarCloud fixes also went into the shared CI workflows, and
we met with SonarCloud to look at how we can improve our setup.

Container images are in Dependency-Track. Until now it only scanned source code, so repos that
build images had no coverage of base-image packages or anything added at build time. A new shared
workflow uploads image SBOMs, and more repos will follow. If your repo builds images, reach out and
we'll help you set it up.

Products moving to production.

 • Clearline went to production for the first time. We fixed customer identity-sync issues and helped get
   sign-up ready. Customer-portal MFA is on in development, stage and production. Clearline uptime
   checks now run in production monitoring instead of GitHub Actions.

 • Fixwell: all Gearbox services run on Argo CD in stage and production, with automated stage releases
   and reviewed production promotions.

 • Fixwell Plans is fully deployed to production. The production infrastructure is up, and capex-planner-
   access is on the production delivery chain. The production apps run on their own Axon Server
   context, and builds use hardened Temurin base images. The rename to fixwell-plans.example.com is live on the
   frontend, and the SendGrid sender domain is being moved now. The stage database was moved to a
   smaller, cheaper tier.

 • Supplier Marketplace: the stage environment is up on the shared US AKS platform to support
   development and testing.

Platform maintenance. Axon Server is upgraded in both the US and EU, and the shared CI workflows
got GitHub Actions upgrades.



Global DevEx & AI for Engineering

reported by Noa Hellström

86 people in 21 teams answered the Q4 DevEx Survey. Thank you! Mika Holm is working on the
results now, and the retros come after that. Want one for your team? Ping Mika.

How the Claude limits work. We got this question a lot, so there's a guide in #general. Type
/usage in Claude Code or Claude Desktop and you'll see how much of each limit you've used and when
it resets. Shared Services only has a monthly limit, no 5-hour or weekly one. If you need more, ask your
manager and they'll take it to Robin.

About 90 support requests closed since last month. Claude connectors, GitHub access, seats,
spend limits and plenty more. Keep them coming in #devtools-help, so the answer helps the next
person too.

#kubernetes is open. The ItOps infra team moved over to Slack, so AKS cluster questions go there now.

KITE: we cleaned up the template. The KITE base template is what every KITE repo starts from,
and we merged 38 changes to it since the last newsletter. Almost a quarter of the lines outside the docs
were comments, and in deploy/values.env it was 575 of 680. Agents read all of that, and you pay for it
in tokens. We removed about 15,000 lines and added back about 4,800. Only comments changed, and
the code works exactly as before. values.env is down to 199 lines. There's a new rule of one comment
line by default and three at most, and a CI check stops the comments from growing back. Infra asked for
this after an onboarding PR where 56 of 81 lines were comments.
Also in KITE this month:

 • Agents have to ask before they write to a protected file, shell commands included.

 • Updating from the template no longer overwrites your repo's own Claude settings.

 • A database outage won't restart your pods anymore.

 • The installer works on Northwind Windows laptops, and tells you clearly when Defender blocks a Git tool.

 • A new skill keeps your k6 performance tests in step with your app.

 • There are Java examples for lint (Spotless) and mutation tests (PITest).

 • Apps behind SSO can open specific routes to machine clients, like a webhook.

 • Team Key Vaults can turn on purge protection, so a deleted secret can be restored.

 • nwx kite install can run without asking questions, so an agent can do the whole install.

Big thanks to Camille Durand, Rani Haddad, Billie Jonsson and Toni Eklund for their PRs, and to Vic
Lundqvist, Dana Kowalski and Arman Qasemi for giving KITE a spin this month.



Verification Platform

reported by Camille Durand

We're a team now. The biggest news this month is the new Verification Platform team, announced in
#general on 27 November. The work on verification, test tooling and standards now has a full team
behind it, and we're shaping next year's roadmap together right now.

The performance pilot on atlas-portal is done. Tests run every week against a dedicated
environment, covering eight journeys across ERP and the customer portal. The load test held without a
single error up to 2.6 times the busiest production hour. On the security side, the second pilot has just
started on an app built with Lovable, to see what the scanning finds in a vibe-coded application. Want
performance tests, security tests or both for your own application? Tell us in #testing-help and we will gladly help you set them up.

Test guild. In November, Rani Haddad and Taylor Popescu from Meridian showed how to get started with
performance testing in KITE, and Ariel Ortega took on how to test a non-deterministic system like
the Domain MCP. Thank you all! On 16 December, Rani and Taylor return with the security counterpart, and
Sasha Lindqvist rounds off the session with her Sentry skills. The programme is in #testing-talk and
everyone is welcome. Not on the invite? Ping Camille.

Testing standards. Ours are minimal by design, which is why every team is expected to follow them.
Start with the KITE base template's testing rules. What has not moved there yet still applies from the
playbook standards.
DevOps & Infra - Swedish Platform

reported by Frankie Jansson


Infrastructure
 • Stenhus. The portal is deployed on Stenhus's production servers, with its own address
   (forening.example.com), email sending, BankID and error monitoring in place. There's also a test
   environment where Stenhus can try things out before they go live.

 • Old servers rebuilt. Every test, staging and training environment has moved off our three oldest
   servers onto the new shared platform. The old machines are rebuilt, and all our server clusters are
   patched and on paid vendor support.

 • Backups we actually test. Every client's backup is restored and checked automatically every night.
   Restore guides are written up, including how to bring back a few lost rows instead of a whole
   database.

 • Bunkern. The power upgrade is in and a firewall unit has been swapped.

 • Kvist. Kvist is slowly moving over to us. Its releases, access and passwords are now handled the
   same way as the portal's.

 • Faster portal. The portal does less work on every page load. It finds the right page faster, checks
   feature flags once per page instead of many times, and counts to-dos in the database. We also fixed
   a few slow lookups in the AI Case Platform.

Security
 • Access-control sweep. We found and fixed 15 places where a logged-in user could see or change
   other clients' data, or where a specially crafted request could reach the database. More fixes are in
   review.

 • Blocking malicious traffic. Shipped. Known bad traffic is now blocked automatically before it
   reaches the portal, on all production servers.

 • Security monitoring. Logs from every server now go to one central place. We get alerts on
   suspicious logins, unexpected server access and attempts to guess a way into other clients' data.
   This is the first step toward a proper security operations setup.

 • CrowdStrike trial. CrowdStrike's security agent, which watches each server for attacks and
   suspicious activity, is running on 34 servers. That covers all production, test environments that hold
   real customer data, and our own infrastructure. Next we compare it with Microsoft Defender before
   picking one for good.

 • Critical patches. We patched a critical Java vulnerability in Kvist.

 • Internal tools. In Authentik you now get access to each internal tool through your group membership.
   Anyone outside the right group is denied.

 • In progress. Turning on the new page-by-page permission rules. They're installed, behind an off
   switch for now.

DevEx
 • Faster tests. The backend tests now run in parallel. They're so fast people think it's broken.
 • Preview environments. These are now the standard way to test a pull request. They're more reliable
   and give clearer error messages when something goes wrong.

 • More test environments. Teams now have dedicated environments for performance testing, Smarta
   Förvaltare, Stenhus and more.

 • Background jobs. Developers can see the background job queues and retry failed jobs themselves,
   without asking us. The scheduler no longer drops jobs when it restarts, and queues will soon share
   workers by priority.

 • proxy-mcp. Claude can now also look at how production database queries perform.

Integrations
 • Entra login. Shipped. PMX users can log in with their Microsoft account, and it's built so other login
   providers can be plugged in the same way.

 • Real-time. The real-time service is now running in production for Grannly and Fastra.

Tech debt
 • Legacy removal. We deleted the old revision module and everything that depended on it, the board
   portal's unused annual accounts module, and another batch of files that nothing calls anymore.
   Logged-in sessions now run through one shared system instead of separate old and new ones.

 • Batch scripts. Teams told us which old scripts they still need, and we cut the rest. 12 folders are
   gone completely, 14 more have been trimmed file by file, and the unused standalone scripts are
   deleted too.

 • Settings overhaul. We started splitting the portal's one giant settings table into clearly defined
   settings, per-client options in their own tables, and secrets in a vault. It's a big set of changes, now in
   review.

 • Next on legacy. Moving the mortgage job before 1 January, switching agreement PDFs to the
   standard library, taking the rest of login out of the old code, and upgrading to the latest PHP version.



DevOps & Infra - NovaPM and Hostly

reported by Ronnie Ekdahl


Infrastructure
 • Same region as production. Development and staging now run in production's US Azure region,
   and the old Swedish stacks are gone, so pre-production behaves like production.

 • Edge protection. All API, portal and media traffic now passes through a web application firewall with
   per-client rate limits, blocking direct access to the app servers. We also removed five unused API
   gateways.

 • File backups. Production and staging file storage now backs up daily to a geo-redundant vault with
   90-day retention and delete protection.

 • Cost budgets. Every Azure subscription now has a monthly budget that alerts at 100% of forecasted
   or actual spend.
Security
 • Default-deny API access. Every API route must now explicitly declare who may call it, and
  undeclared routes are denied automatically.

 • Supply-chain hardening. Base images across all five apps are pinned to exact versions and
  mirrored in our own registry, so deploys no longer depend on Docker Hub. Dependency checks now
  block pull requests only on newly introduced high or critical issues, and urgent alerts post to Slack in
  self-resolving threads.

DevEx
 • Unattended delivery (Dispatchly). In progress: we're building a service that takes a ticket from
  planning through implementation, review and merge in isolated cloud workers, around the clock.
  When a run hits uncertainty, it pauses for a human hand-off. It's still under active rework, and it's
  already delivering real pull requests across its own codebase and our platform.

 • Mutation testing across all apps. Automated mutation testing (planting small bugs to test our tests)
  now runs on pull requests across all five apps, checking for 80% coverage on changed lines, with
  scoped checks cutting run times by more than half.

 • Flaky tests and Safari coverage. Unreliable tests in our main app suites now retry once in CI, are
  tracked over 14 days, and open fix tasks with failure traces. Nightly end-to-end smoke checks also run
  on WebKit (Safari's engine) alongside Chrome.

Observability
 • Load-test regression tracking. Nightly load tests now compare each route against the previous
  seven nights in a single verdict, catching gradual slowdowns even under the latency budget.



That's a wrap for 2026. Happy holidays! See you in January. Send feedback and suggestions to #platform-help.