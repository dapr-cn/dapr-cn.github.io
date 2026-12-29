# dapr-cn.github.io

Published static site of the Chinese Dapr documentation. The `gh-pages` branch of this repository holds the generated HTML, and the source is the `dapr-cn/docs` repository.

## What is here

- The repository root (`concepts/`, `contributing/`, `developing-applications/`, `getting-started/`, `operations/`, `reference/`): the generated pages of the Simplified Chinese site.
- `en/`: the generated pages of the English site.
- `zh-hans/`: HTML pages that redirect to `https://docs.dapr.io`, plus its sitemap.
- `index.html`, `404.html`, `index.xml`, `sitemap.xml`, `robots.txt`: site entry points and metadata.
- `css/`, `scss/`, `js/`, `webfonts/`, `favicons/`, `images/`: static assets.
- `docs/`, `code/`: downloadable files published with the docs (for example the security audit PDFs, dashboard JSON files, and YAML config samples).
- `presentations/`: slide decks (PDF and ZIP).
- `.nojekyll`: keeps GitHub Pages from running Jekyll on the output.

## Building and running

There is nothing to build or test here. Most commits are a deploy of the output of `dapr-cn/docs`, and its message names the source commit, for example `deploy: dapr-cn/docs@<sha>`. The other commits maintain this repository itself, such as its documentation and the sync workflow.

## History

Each deploy is one commit on `gh-pages`. The commit message is the only link from a deployed state back to the source commit.

## Remotes

- `origin`: the local Git hub, the working remote.
- `github`: the public host, `github.com/dapr-cn/dapr-cn.github.io`.
