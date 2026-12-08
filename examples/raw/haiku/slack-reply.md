Here's a reply you can post in the thread:

> Thanks for raising this! I dug into it, and I don't think bumping the pool to 50 will help. Pool usage peaks at 12 of 20 connections, so we aren't running out of connections. The timeouts come from one slow query on the reports page: `reports.created_at` has no index, so Postgres does a full table scan across ~40M rows on every load. Requests take long enough to time out, and more pool connections would just let more of those slow scans run at once and add load on the database.
>
> The fix is an index on `reports.created_at`, created with `CREATE INDEX CONCURRENTLY` so it doesn't lock the table. I can open a PR for that. Once it's in, I'll confirm with `EXPLAIN ANALYZE` on the reports query that it's using the index and check the page latency. I'd leave the pool at 20 unless we see real saturation after that.
