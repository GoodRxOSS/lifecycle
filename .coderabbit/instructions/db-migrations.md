---
id: db-migrations
name: Database migrations
paths:
  - "src/server/db/migrations/**"
---

- Migrations are Knex TypeScript files with a numeric prefix. A new migration takes the next free number; existing migrations that have shipped are never edited.
- The previous application version keeps serving traffic while a migration runs. Flag changes it cannot tolerate: dropped or renamed columns and tables still in use, new NOT NULL columns without a default, and changed column types.
- Flag operations that lock or rewrite large tables (builds, deploys, deployables, pull_requests, build_events, agent tables). Indexes on existing tables use `CREATE INDEX CONCURRENTLY`, which needs `export const config = { transaction: false }`, and must handle an invalid index left by an earlier failed run.
- Backfills run in bounded batches.
- `down` reverses `up`, or the migration states why it cannot.
- Model and type changes that read new columns ship in the same pull request as the migration.
