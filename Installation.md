# Installation

## Homebrew (recommended)

```
brew tap Ayush2966/tap
brew install agentbox                  # the CLI
brew install --cask agentbox-desktop   # the macOS app (optional)
```

`brew upgrade agentbox agentbox-desktop` updates them later.

## go install

```
go install github.com/Ayush2966/Agent-Box/cmd/agentbox@latest
```

`go install` builds without the dashboard (everything else works; `agentbox ui` says so). Release binaries and the Homebrew build include it.

## From a checkout

```
make build      # the CLI with the dashboard embedded (needs Node 20+)
make desktop    # build/Agentbox.app on macOS (needs the Xcode Command Line Tools)
```

## Requirements

- macOS or Linux, git ≥ 2.38.
- For a Postgres box: `pg_dump` and `pg_restore`.
- For a MySQL/MariaDB box: `mysql` and `mysqldump`.
- For a MongoDB box: `mongodump` and `mongorestore` (the MongoDB Database Tools).
- For Compose: Docker with Compose v2.17+ (for `up --wait`).

The daemon starts itself on the first command; there is nothing to run by hand.
