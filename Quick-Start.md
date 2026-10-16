# Quick Start

```
cd your-repo
agentbox init          # writes a starter agentbox.yaml. Review it.
agentbox new feature-x # prints the box dir: point your agent there
agentbox ui            # web dashboard; the box also answers at http://feature-x.localhost:7777/
agentbox tui           # the same dashboard in your terminal
agentbox logs feature-x -f
agentbox merge feature-x
agentbox rm feature-x
agentbox pr 123        # review a pull request: box pr-123 from its head, at http://pr-123.localhost:7777/
```

## Step by step

1. **Install** the CLI (see [[Installation]]). The daemon starts itself on the first command.

2. **Describe the repo once.** `agentbox init` drafts `agentbox.yaml` by recognising your stack (Vite, Next.js, webpack, CRA, Angular, Nuxt, NestJS, plain Node, Go, Rails, Django). Check three fields:
   - `setup`: the command that makes a fresh checkout runnable (`npm ci`, `go mod download`, …). Use what works in *this* repo; for example pl-web-rms needs `npm ci --legacy-peer-deps`.
   - `dev`: the command that starts the dev server on the port agentbox hands out.
   - `ports`: the env var names your app reads its ports from, e.g. `[APP_PORT]`.

3. **Make the dev server take its port from the env.** Every box gets a different port, so a hard-coded one breaks the second box. Both `setup` and `dev` run through a shell, so a flag is enough:
   - webpack: `dev: npm start -- --port "$APP_PORT"`
   - Vite: `dev: npm run dev -- --port "$APP_PORT" --strictPort`
   - Next.js: `dev: npm run dev -- -p "$APP_PORT"`
   - Express/Node: `app.listen(process.env.APP_PORT || 3000)`
   - Go: `os.Getenv("PORT")`

4. **Keep secrets and local overrides working.** The box's env file is written from `env.template` plus agentbox's own vars. If your app reads a git-ignored `.env.local`, point both at it so the tracked `.env` stays clean inside the box:
   ```yaml
   env: { template: .env.local, file: .env.local }
   ```
   Other untracked files (`.npmrc` with a token, certificates) go under `copy:`.

5. **Create a box and hand it to the agent.** `agentbox new feature-x` creates the worktree (branch `agentbox/feature-x`, cut from your current HEAD), allocates ports, copies the database, runs setup, starts dev, and prints the directory. `cd` your agent there. The app answers at `http://feature-x.localhost:7777/` in Chrome, Firefox and Edge.

6. **Watch, intervene, finish.** `agentbox ui` or `agentbox tui` show every box live. `agentbox exec feature-x -- npm test` runs in the box's env. When the work is good, `agentbox merge feature-x`; then `agentbox rm feature-x`.

If `agentbox new` fails during `setup`, the box is rolled back and the last output lines are printed. Fix `setup` and run `new` again (`--keep-failed` keeps the half-built box for a look). `agentbox check --setup --dev 60s` rehearses all of this without creating a real box.
