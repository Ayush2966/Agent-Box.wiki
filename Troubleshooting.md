# Troubleshooting

## "worktree failed: … is not a branch, tag or commit"

`--from` (or **Start from**) was a branch that exists only on origin and your checkout hasn't fetched. Newer agentbox resolves a bare `release/x` to `origin/release/x` automatically; on an older build, fetch first (`git -C <repo> fetch`) or type `origin/release/x`.

## Setup fails on `npm install`

Some repos only install with a flag. Use what works in that repo, e.g. `setup: npm ci --legacy-peer-deps`. `agentbox check --setup` rehearses it without creating a real box. A failed `new` rolls the box back and prints the last output.

## The box's URL shows "not answering", or the dev server seems up but nothing loads

The dev server must bind the port agentbox gave it, on a loopback address. Make `dev` pass the port (`--port "$APP_PORT"`, `-p`, or `PORT` in the env). Vite on recent Node binds `[::1]` only; agentbox's proxy tries `127.0.0.1` then `[::1]`, so no `--host` is needed on a current build.

## `*.localhost` doesn't resolve

Chrome, Edge and Firefox resolve it; Safari and `curl` on macOS don't. Use `curl -H 'Host: a.localhost' http://127.0.0.1:7777/`, or add `127.0.0.1 a.localhost` to `/etc/hosts`.

## The tracked `.env` shows as modified inside a box

agentbox wrote its managed vars into the file your `env.file` names (default `.env`). Point it at a git-ignored file instead: `env: { template: .env.local, file: .env.local }`. `agentbox check` warns about this.

## A database says it already exists

A leftover copy from a crashed box. `agentbox doctor --fix` drops orphaned box databases; `agentbox prune` removes stopped and failed boxes and their databases.

## Backends that fetch config from a cluster won't boot

Services that read their configuration from a network config service at startup need that configuration locally. Provide it with `env.files: [config/local.env]` (layered into the box's env), plus whatever local-mode flags the service supports.

## The daemon

`agentbox daemon status` shows whether it's running and where. `agentbox daemon restart` picks up changes to `~/.agentbox/config.yaml` (it stops dev servers but never touches worktrees or your work; `agentbox start <name>` brings them back).
