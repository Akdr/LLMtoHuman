I'd hold off on bumping the pool. It won't fix the timeouts.

I dug into it: the reports page is slow because of one query. There's no index on `reports.created_at`, so it does a full table scan on ~40M rows every time. The pool isn't the bottleneck. Usage peaks at 12 of 20 connections, so we never run out. Going to 50 would just let more of those slow scans run at once, which could make things worse for the DB.

Proposed fix is to add the index:

```sql
CREATE INDEX CONCURRENTLY idx_reports_created_at ON reports (created_at);
```

(`CONCURRENTLY` so it doesn't lock writes on the table while it builds. It'll take a while on 40M rows.)

Once it's in, I'll check `EXPLAIN ANALYZE` to confirm the query uses it. Happy to put up the migration if no one objects.
