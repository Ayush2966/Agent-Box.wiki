# Databases

Each box gets its own copy of the dev database, so one agent's migrations or deletions never touch another's. Set `db:` in `agentbox.yaml`:

```yaml
db:
  driver: postgres            # postgres | mysql | mongo | sqlite
  url_env: DATABASE_URL       # the env var the box's app reads
  source: postgres://localhost:5432/myapp   # your dev database
```

`db.url_env` receives a URL (or path) pointing at the box's own copy. `agentbox db refresh` re-snapshots the source so new boxes start from its current contents; existing boxes keep their copies.

## Postgres

`driver: postgres`, a `postgres://` source, and `pg_dump`/`pg_restore` on PATH. agentbox builds a `_agentbox_tpl` template from a `pg_dump` snapshot, then clones each box instantly with `CREATE DATABASE … TEMPLATE`, so your main database can stay in use. `agentbox new --terminate` kills stray connections to the template if a clone is blocked.

## MySQL / MariaDB

`driver: mysql`, a `mysql://` source, and `mysql`/`mysqldump` on PATH. Each box gets `<db>_agentbox_<box>`, a fresh dump of the source. The `db.source` user needs `CREATE` and `DROP` globally plus read access to the source (`SELECT`, `SHOW VIEW`, `TRIGGER`, `EVENT`; routines need `SHOW_ROUTINE` on MySQL 8.0.20+). With GTIDs on, the dump uses `--set-gtid-purged=OFF`, which needs MySQL's own `mysqldump` (MariaDB's rejects the flag). See `examples/node-mysql`.

## MongoDB

`driver: mongo`, a `mongodb://` or `mongodb+srv://` source with the database in the path, and `mongodump`/`mongorestore` on PATH. Each box gets `<db>_agentbox_<box>`, dumped from the source and renamed on restore. The `db.source` user needs to read the source and create and drop the box databases. Works with a local server or an Atlas cluster (reachable from a laptop). See `examples/node-mongo`.

## SQLite

`driver: sqlite`, `url_env` (e.g. `DATABASE_PATH`), and a `source` file path inside the repo. The box gets a copy of the file in its worktree, so there is nothing to clean up on `rm`.

## Safety

A box database is never dropped on top of an existing one of the same name — a leftover is reported by `doctor` as `orphan_db` and removed by `doctor --fix` or `prune`. Two checkouts of one repo can share a source and a box name, so agentbox refuses rather than overwrite.
