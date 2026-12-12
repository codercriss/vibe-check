# Speed and alerts

## Are your common queries indexed?
List your most frequent filters, joins and sorts. For "my latest orders":
```sql
CREATE INDEX orders_user_date ON orders (user_id, created_at DESC);
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 1 ORDER BY created_at DESC LIMIT 20;
```
- Test with realistic amounts of data; small tables may be scanned even with an index
- `EXPLAIN ANALYZE` really runs the query, so don't use it casually on writes
- On a busy live Postgres table, use `CREATE INDEX CONCURRENTLY`
- Paginate lists. Don't index every column, since indexes slow writes

## Will you know if it breaks?
- Error tracking (such as Sentry) for frontend and backend
- An uptime monitor on a `/health` route that also checks the database
- Alerts for error spikes, failed payments and unusual spending
- Send alerts somewhere you will see them

**Test:** cause a harmless error on staging. If no message reaches you, you don't have an alert yet.
