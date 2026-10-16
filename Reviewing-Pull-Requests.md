# Reviewing Pull Requests

```
agentbox pr 123
```

Fetches pull request 123's head from origin (GitHub, GitLab, Gitea) and creates box `pr-123` on that commit, printing the request's web page. A minute later the branch is running at `http://pr-123.localhost:7777/`, with its own database copy and dev server, and nothing to tear down afterwards.

```
agentbox pr 123 --name review-123   # choose the box name
agentbox pr 123 --no-dev            # don't start the dev server
agentbox rm pr-123                  # done
```

- The number is the one in the pull request's URL. The repo's `origin` must be where the request was opened.
- GitLab merge requests work too (`refs/merge-requests/<n>/head`).

## Trust

The request's code runs on your machine like any checkout: `setup` (package installs and their scripts) and the dev server execute whatever the branch contains. `agentbox.yaml` itself is read from your main checkout, never from the request.

For a contributor you do not trust, pass `--no-dev` and read the diff first (the box page's **Diff** tab, or `agentbox exec pr-123 -- git diff`), then `agentbox start pr-123` when you are satisfied.
