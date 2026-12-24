# AGENTS.md

Guidance for agents working in this repository. `README.md` describes what the repository is. This file holds the rules.

## What this repository is

The `gh-pages` output of `dapr-cn/docs`: generated static HTML, assets and sitemaps. It has no source files. Apart from `README.md`, `AGENTS.md`, `.hagicode/project.yaml` and `.gitea/workflows/sync-branches.yml`, the tracked files are copied from the `dapr-cn/docs` build.

## Workflow and remotes

- Workflow form: `local-hub-source` (from `.hagicode/monospecs.yaml`).
- The default branch is `gh-pages` (`origin/HEAD`), and it is the branch that is checked out.
- `origin` is the local Git hub and the working remote. Commit on `gh-pages` and push with `git push origin gh-pages`. The hub relays to the public host.
- Never push to the `github` remote directly, and never force-push.
- `.gitea/workflows/sync-branches.yml` syncs `gh-pages` from the hub to GitHub. Do not add a push mirror or a second sync workflow next to it.

## Rules

- Do not hand-edit generated files (HTML, CSS, JS, sitemaps, `index.xml`). A fix belongs in the source repository `dapr-cn/docs`, and then the site is deployed again.
- Keep `.nojekyll`. It disables Jekyll on GitHub Pages.
- Do not rewrite history on `gh-pages`. The `deploy: dapr-cn/docs@<sha>` commits are the record of what was deployed.

## Commands

No build or test commands exist here. Read-only checks are enough: `git log --oneline`, `git ls-files`.
