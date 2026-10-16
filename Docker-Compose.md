# Docker Compose

If your dev environment is `docker compose up`, add `compose:` to `agentbox.yaml`:

```yaml
compose:
  file: compose.yaml     # default: compose.yaml / compose.yml / docker-compose.yml / docker-compose.yaml
  services: [redis]      # default: all services
  wait: 60s              # up --wait timeout (default 60s)
ports: [REDIS_PORT]      # a free host port per box
```

Every box gets its own Compose project (`agentbox-<repo>-<box>`): its own containers, volumes and host ports. Write host ports as `"${REDIS_PORT}:6379"` in the compose file and list `REDIS_PORT` under `ports:` — agentbox allocates a free port per box and the box's `.env` feeds it to Compose.

The stack comes up with the box (`up -d --wait`), stops and starts with it, and is removed with `rm` (`down -v`). `doctor` finds Compose projects without a box.

**Leave `container_name:` out.** Container names must be unique on the host, so a `container_name:` stops a second box from starting. See `examples/compose-redis`.

Needs Docker with Compose v2.17+ (for `up --wait`).
