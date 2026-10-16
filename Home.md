# agentbox

**Isolated dev environments for parallel AI coding agents.**

Running several agents (or your own tickets and PR reviews) on one repo? They fight over branches, `node_modules`, ports and the dev database. `agentbox new feature-x` gives each one its own git worktree, free ports, a copy of the database, its own `.env`, and a running dev server, in seconds. Finishing is `agentbox merge`; throwing a box away is `agentbox rm`.

```
$ agentbox new a && agentbox new b && agentbox new c
$ agentbox ls
NAME  STATE    PORTS           DB                AHEAD  DIRTY
a     running  APP_PORT=20000  myapp_agentbox_a  0      0
b     running  APP_PORT=20001  myapp_agentbox_b  2      1
c     running  APP_PORT=20002  myapp_agentbox_c  0      3
```

## Install

```
brew tap Ayush2966/tap
brew install agentbox                  # the CLI
brew install --cask agentbox-desktop   # the macOS app (optional)
```

macOS and Linux. Needs git ≥ 2.38; `pg_dump`/`pg_restore`, `mysql`/`mysqldump`, or `mongodump`/`mongorestore` for the matching database; Docker with Compose v2.17+ for compose.

## Pages

- **[[Installation]]** — the CLI, the app, building from source
- **[[Quick Start]]** — from `init` to a running box
- **[[Configuration]]** — the full `agentbox.yaml` reference
- **[[Commands]]** — every subcommand
- **[[Dashboard and TUI]]** — the web dashboard and the terminal UI
- **[[Databases]]** — Postgres, MySQL/MariaDB, MongoDB, SQLite
- **[[Docker Compose]]** — a Compose project per box
- **[[Multi-repo Workflows]]** — one feature across several repos, and `links:`
- **[[Reviewing Pull Requests]]** — `agentbox pr`
- **[[Desktop App]]** — the macOS app
- **[[Troubleshooting]]** — common errors and fixes

## How it works

A small daemon (started automatically) owns every box and serves a local API on a Unix socket and `127.0.0.1:7777` (token-protected). Boxes live in `~/.agentbox/boxes/`, outside your repo, so your file watchers never see them. Postgres boxes are cloned with `CREATE DATABASE … TEMPLATE` from a `pg_dump` snapshot, so cloning is instant and your main database can stay in use.
