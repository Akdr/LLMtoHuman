Here's a reply you can post:

> I'd hold off on bumping the pool. I dug into the timeouts and they come from a single slow query: there's no index on `reports.created_at`, so it's doing a full table scan on ~40M rows. Pool usage peaks at 12 of 20 connections, so we're not running out of connections, and raising the limit wouldn't make that query any faster. It could also put extra load on Postgres.
>
> The fix is to add an index on `reports.created_at`. On a table this size we should create it with `CREATE INDEX CONCURRENTLY` to avoid locking writes. I can put up a PR for the migration if that works for everyone.

If you want a shorter version, you could trim it to:

> Pool isn't the bottleneck (peaks at 12/20). The timeouts are from one query doing a full scan on `reports.created_at` (40M rows, no index). Adding an index should fix it, so let's do that instead of raising the pool size. I'll open a PR with a `CREATE INDEX CONCURRENTLY` migration.
