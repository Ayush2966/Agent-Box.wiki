# Configuration

Two files: `agentbox.yaml` per repo (committed, describes how the repo runs), and `~/.agentbox/config.yaml` (this machine's daemon settings).

## agentbox.yaml

At the repo root, read from your main checkout (so uncommitted edits apply):

```yaml
version: 1
setup: npm install            # runs once per new box
dev: npm run dev              # supervised; restarted with backoff if it crashes
ports: [APP_PORT, API_PORT]   # each gets a free port per box
proxy: APP_PORT               # which port http://<box>.localhost:7777 forwards to (default: the first)
db:
  driver: postgres            # postgres | mysql | mongo | sqlite
  url_env: DATABASE_URL
  source: postgres://localhost:5432/myapp
compose:                      # optional: a Docker Compose project per box
  file: compose.yaml          # default: compose.yaml / docker-compose.yml
  services: [redis]           # default: all services
env:
  template: .env.example      # copied and rewritten into the box's .env
  files: [config/local.env]   # extra env files layered in (later wins; set and ports win over them)
  set: { NODE_ENV: development }
copy: [.env.local]            # untracked files to copy from your main checkout
links:                        # optional: the same-named box in another repo
  API_URL: api-admin          #   http://<box>.<repo-id>.localhost:7777/  (for the browser)
  API_ADDR: api-admin:addr    #   127.0.0.1:<its port>                    (for server-to-server)
```

Your app must read its ports from these env vars; boxes can't share a hard-coded port.

### Keys

- **`setup`** — runs once per box, in the worktree, with the box's env. Prefer a reproducible install (`npm ci`, `--frozen-lockfile`).
- **`dev`** — the supervised dev server; it must bind the port agentbox gives it.
- **`ports`** — env var names; each gets a free port per box.
- **`proxy`** — which port `http://<box>.localhost:7777/` forwards to (default: the first of `ports`).
- **`db`** — see [[Databases]].
- **`compose`** — see [[Docker Compose]].
- **`env.template`** — a file copied and rewritten into the box's env file; its managed keys are rewritten in place, new ones appended.
- **`env.file`** — the env file written in the box (default `.env`).
- **`env.files`** — extra env files layered in order (later wins), under `env.set` and the managed ports/db/links. Use them to inject a local config a service needs to boot.
- **`env.set`** — fixed values.
- **`copy`** — untracked files copied verbatim from your main checkout into each box.
- **`links`** — see [[Multi-repo Workflows]].

The managed vars every box gets: its ports, `db.url_env`, `AGENTBOX_NAME`, `AGENTBOX_ROOT`, `COMPOSE_PROJECT_NAME` (with compose), and any `links`.

Validate it any time: `agentbox check` (and `--setup --dev 60s` to rehearse a box without the daemon). See [[Commands]].

## ~/.agentbox/config.yaml

```yaml
api_addr: 127.0.0.1:7777        # loopback only; a LAN/wildcard address is rejected
boxes_dir: ~/Desktop/agentbox-boxes   # where new box worktrees live (default: ~/.agentbox/boxes)
editor: "Visual Studio Code"    # agentbox open / dashboard Open in editor; else code, cursor, zed… on PATH
terminal: ""                    # agentbox open --terminal (macOS default: Terminal)
notifications: true             # desktop notifications for crashes/failures/ready (false to disable)
port_range: [20000, 29999]      # the pool boxes get their ports from
```

Changes apply on `agentbox daemon restart`. Only new boxes move when `boxes_dir` changes; existing boxes keep their stored path. The daemon's state, logs and token always stay in `~/.agentbox`.
