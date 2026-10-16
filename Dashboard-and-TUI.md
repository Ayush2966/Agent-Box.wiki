# Dashboard and TUI

## Web dashboard

`agentbox ui` opens `http://127.0.0.1:7777/ui/`, signed in via a one-time link.

- Repos sit in the **left sidebar**, grouped by their parent folder, with a dot for running / failed / creating boxes and a filter above a long list.
- Pick a repo to see its boxes live: state, URL, git ahead/behind/dirty. Each box has **Copy path** (for your agent) and Start/Stop/Open.
- A box's page has **Overview** (a "Point your agent here" card with copy buttons, details, measured disk usage, managed env), **Logs** (streaming, with a filter box and an "errors only" toggle), **Diff**, and a **Danger** zone (merge, remove).
- **Open in editor / Terminal / Reveal** open the box on your machine.
- **All boxes** at the top lists every box across all repos in one table, with a filter — the view for a feature that spans repos.
- **New box** (`n`) can tick other repos to create the same-named box in each at once. See [[Multi-repo Workflows]].
- **Prune** on a repo removes its stopped and failed boxes.

There is no native `<select>` anywhere, because the desktop app's macOS webview mispositions them.

## Terminal UI

`agentbox tui` is the same dashboard in your terminal: a live table of every box (`r` cycles repos, `/` filters). Keys:

| key | action |
|---|---|
| `enter` | open the box (overview, logs, diff) |
| `n` | new box |
| `s` | start / stop |
| `x` | remove |
| `m` | merge |
| `e` | shell into the box with its env |
| `E` | open the box in your editor |
| `o` | open the box's URL |
| `d` | doctor |
| `?` | every key |
| `q` | quit |

## Box URLs

Every box with ports is served at **`http://<box>.localhost:7777/`** (or `http://<box>.<repo-slug>.localhost:7777/` when two repos share a box name). The daemon forwards to the port named by `proxy:` (default: the first of `ports`), WebSockets included. A box that is stopped or still being created gets an explanatory page.

Chrome, Edge and Firefox resolve `*.localhost` on their own. Safari and `curl` on macOS do not: use `curl -H 'Host: a.localhost' http://127.0.0.1:7777/`, or add `127.0.0.1 a.localhost` to `/etc/hosts`. Your app should use relative URLs (or honour `X-Forwarded-Host`) rather than redirecting to `http://localhost:3000`.
