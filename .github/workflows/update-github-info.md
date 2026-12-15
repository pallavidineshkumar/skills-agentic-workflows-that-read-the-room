---
name: update-github-info
description: Keep Mona's GitHub Info page current with practical, source-attributed updates.
intent: Keep the GitHub Info page useful and current for developers with concise updates from official GitHub Blog and Changelog sources.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
  pull-requests: read
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    base-branch: main
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/ with the web-fetch
tool.

Select only recent items that are useful to developers and not already covered
on the page. Keep summaries short and practical, preserve Mona's editorial
angle and the page's existing evergreen themes, and link each update directly
to its GitHub Blog or Changelog source. Do not infer details that the sources
do not state.

Update only `site/content/github-info.md`. If neither source has a relevant
update, or the page already covers the relevant items, use `noop` with a brief
reason. If a required source or the target page cannot be read, use
`report_incomplete` and explain what was unavailable.

When the page changes, open one review-ready pull request against `main` using
the configured `create-pull-request` safe output. Summarize the updates and
cite their sources in the PR description, and invite Mona to review it. Never
write directly to `main` or use GitHub APIs, the GitHub CLI, or other tools to
create or push a branch or pull request. Do not include any file outside the
configured `allowed-files` path.
