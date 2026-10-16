# Commands

| Command | |
|---|---|
| `init` | draft `agentbox.yaml` from the repo |
| `check [--setup] [--dev 60s]` | validate `agentbox.yaml`; with flags, rehearse setup and the dev server in a throwaway worktree (no daemon; for CI) |
| `new <name> [--from REF] [--no-dev]` | create a box |
| `pr <number> [--name N] [--no-dev]` | create a box from a pull request on origin (`pr-<number>`; GitHub, GitLab, Gitea) |
| `ls [--all] [--json]` | list boxes |
| `logs <name> [-f]` | setup + dev-server output |
| `start` / `stop <name>` | control the dev server |
| `exec <name> -- <cmd>` | run a command in the box with its env |
| `open <name> [--terminal\|--files]` | open the box in your editor (or a terminal / the file manager) |
| `merge <name> [--squash]` | merge into the main checkout's current branch (never forces) |
| `rm <name> [--force] [--keep-branch]` | remove; asks before discarding work |
| `prune [--all] [--force]` | remove the stopped and failed boxes (this repo, or every repo) |
| `db refresh` | re-snapshot the source database |
| `doctor [--fix]` | find and safely repair drift |
| `ui [--no-open]` | open the web dashboard (signed in) |
| `tui [--all]` | terminal dashboard |
| `daemon status \| stop \| restart` | manage the background daemon |
| `version` | print the version |

`--repo <path>` points any command at a repo other than the current directory.

## Notes on a few

- **`new --from REF`** — a branch, tag or commit to start from (default: your current HEAD). A branch that exists only on origin works by its plain name (`release/x`); agentbox resolves it to `origin/release/x`.
- **`pr <number>`** — fetches the pull request's head from origin and boxes it as `pr-<number>`. The request's code then runs on your machine like any checkout; for a contributor you do not trust, pass `--no-dev` and read the diff first. See [[Reviewing Pull Requests]].
- **`check`** — validates the config and the files it names, and warns about the classic mistakes (a dev command that never gets the port, a tracked env file). `--setup --dev 60s` creates a temporary worktree of HEAD with free ports, runs setup, starts dev and waits for its port, then removes everything. No daemon; commit `agentbox.yaml` and run it in CI.
- **`open`** — asks the daemon (which runs on your machine) to open the box in your editor, a terminal, or the file manager. Set `editor:`/`terminal:` in `~/.agentbox/config.yaml`.
- **`merge`** — merges `agentbox/<name>` into the branch checked out in your main checkout; it refuses when either side has uncommitted changes and never switches branches for you.
- **`prune`** — removes every stopped or failed box at once; running and ready boxes are left alone, and a box with unmerged work is kept unless `--force`.
- **`doctor`** — finds drift (orphaned databases, stray ports, a missing worktree) and, with `--fix`, repairs what is safe.
