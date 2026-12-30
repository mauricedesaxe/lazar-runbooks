# Database migrations

Schema changes and data backfills are one of the easiest ways to cause downtime or silent corruption. Keep migrations simple, forward-only, and tested against the real database engine. A repository's own migration rules win on its turf.

```mermaid
flowchart LR
    S1["1. Expand<br/>Add new column/table"] --> S2["2. Dual-Write<br/>Write old + new from cutoff"]
    S2 --> S3["3. Backfill<br/>Idempotent copy before cutoff"]
    S3 --> S4["4. Switch Reads<br/>Verify parity, move readers"]
    S4 --> S5["5. Contract<br/>Drop old column in later deploy"]
```

## Core rules

- **Never edit a shipped migration.** Once a migration has been applied to a shared environment or production, treat it as immutable. Fix mistakes by adding a new migration.
- **Forward-only migrations.** Do not maintain down migrations. Down scripts are rarely tested in production and tend to fail or destroy data when you reach for them during an incident. Rely on tested backups and forward fixes instead.
- **Use the simplest path when safe.** If no live reader or writer breaks during the change (for example adding a nullable column or a new table), run a plain migration. Small backfills can live in the same migration if they are fast and idempotent.
- **Make every backfill idempotent.** Running a backfill twice or resuming it halfway after a crash must converge on the exact same rows without duplicating data.
- **Ship migrations with their code** in the same pull request unless doing so makes the change unsafe or too large.

## Expand and contract for live systems

Whenever live readers or writers cannot tolerate downtime during a rename, split, type change, or database move:

1. **Expand:** Add the new column, table, or target store while keeping the old schema intact.
2. **Dual-write:** Deploy application code that writes to both old and new locations starting at a recorded cutoff timestamp.
3. **Backfill:** Copy historical rows created before the cutoff. Backfill lazily on read when access patterns allow; for large bulk backfills, read source rows from a restored backup rather than hammering the primary production database.
4. **Switch reads:** Move readers to the new location after verifying data parity.
5. **Contract:** Stop writing to the old location, wait until the new path has proved itself in production, and drop the old column or table in a separate later deploy.

For a full walkthrough of a production database move using dual writes, cutoffs, comparison toggles, and row-count checks, see [Two database migrations and a divorce](https://usefathom.com/blog/two-database-migrations-and-a-divorce).

## Postgres lock safety

Postgres takes `ACCESS EXCLUSIVE` locks on many `ALTER TABLE` statements, which queue behind long queries and block all reads and writes behind them.

- **Always build indexes with `CREATE INDEX CONCURRENTLY`.** Postgres forbids concurrent index creation inside a transaction block; use your migration tool's non-transactional escape hatch for index files.
- **Always set a short `lock_timeout`** (for example `SET lock_timeout = '2s';`) before lock-taking DDL so a blocked migration fails fast and retries safely instead of piling up production traffic behind it.
- **Avoid full-table rewrites on large tables.** Changing a column type or adding a `NOT NULL` column with a volatile default rewrites the table. Use `NOT VALID` check constraints followed by `VALIDATE CONSTRAINT`, or expand-and-contract.
- **Lint SQL migrations in CI** with a tool such as [Squawk](https://github.com/sbdchd/squawk) to catch unsafe locks automatically.

## Verification and proof

- **Test on the real database engine in CI.** Never substitute SQLite for Postgres. Run migrations twice in CI: once from an empty database and once against a schema and seed copy shaped like production.
- **Check row counts and aggregates** per table after every backfill or store move.
- **Use request replay diffs for risky model changes.** Replay real scrubbed requests through both the old and new paths and diff the outputs, flagging only responses that differ (the pattern [Jack Ellis](https://x.com/JackEllis/status/2104990205933400473) uses at Fathom).
- **Log scrubbed request inputs from day one** on new APIs so you have real replay traffic ready when a major schema refactor arrives later.

## Pre-ship migration checklist

- [ ] No previously shipped migration file was modified.
- [ ] Every backfill is safe to rerun and does not overload production reads.
- [ ] Postgres indexes use `CREATE INDEX CONCURRENTLY` outside a transaction, and lock-taking DDL sets `lock_timeout`.
- [ ] Live breaking changes follow expand-and-contract across separate deploys.
- [ ] CI verified the migration on the real engine from both empty and production-shaped databases.
