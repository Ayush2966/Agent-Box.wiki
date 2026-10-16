# Multi-repo Workflows

A box is one repo's worktree. For a feature that spans repos, create a box with the **same name** in each repo.

```
for r in api-admin api-unified web-panel; do
  agentbox --repo ~/code/$r new nvo-9743
done
```

Each repo needs its own `agentbox.yaml`. In the dashboard, **New box** has a checklist of the other repos: tick them and the same box is created in each; **All boxes** then shows them side by side. The TUI cycles repos with `r`. Finish the same way: `merge` and `rm` in each repo (or the same loop).

## Wiring the boxes together: `links:`

`links:` in `agentbox.yaml` hands a box the address of the same-named box in another repo (named by folder, or by id like `api-admin-1a2b3c` when two clones share a name):

```yaml
# web-panel/agentbox.yaml
dev: npm start -- --port "$APP_PORT"
ports: [APP_PORT]
links:
  REACT_APP_API_URL: api-admin        # http://nvo-9743.api-admin-1a2b3c.localhost:7777/
  UNIFIED_ADDR: api-unified:addr      # 127.0.0.1:20007
  UNIFIED_PORT: api-unified:port      # 20007
```

- **`url`** (the default) is the proxy URL, for the browser: Chrome, Firefox and Edge resolve `*.localhost`, and each box gets its own origin, so sessions don't bleed between boxes. It is known before the other box exists, so creation order does not matter.
- **`addr` / `port`** are the other box's own port, for server-to-server calls (Go, Node and curl don't resolve `*.localhost` on macOS). They resolve when the other box exists: filled in at creation and refreshed every time the dev server starts, in the env file (managed keys only; your own lines stay) and in the process env.

The linked repo must be one agentbox knows (run any agentbox command in it once). Links show up in the box's **Managed env** on the dashboard.

**Shared backends.** If the frontends are what the agents change, leave the backends on a shared dev environment and create boxes only in the frontend repos — then nothing needs wiring.
