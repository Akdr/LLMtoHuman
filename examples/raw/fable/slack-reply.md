Here's a reply you can post:

> I looked into it, and bumping the pool won't fix this. Pool usage peaks at 12 of 20 connections, so we're not running out.
>
> The timeouts come from one slow query: there's no index on `reports.created_at`, so it does a full table scan on 40 million rows. Adding that index should fix it:
>
> `CREATE INDEX CONCURRENTLY idx_reports_created_at ON reports (created_at);`
>
> `CONCURRENTLY` avoids blocking writes on the table while it builds. I can put up the migration if that sounds good.

I added the last line as an offer to do the migration, so cut it if you'd rather not volunteer.
