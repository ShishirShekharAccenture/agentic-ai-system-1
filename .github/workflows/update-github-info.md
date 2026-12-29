---
name: update-github-info
description: Refresh the GitHub information page from official GitHub sources for Mona's review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    reviewers:
      - mona
    draft: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Read `notes/mona-notes.md` and follow Mona's editorial guidance.

Use web fetch to read:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Review the latest official GitHub Blog, GitHub Changelog, and Awesome Copilot workflows,
then update
`site/content/github-info.md` with a short, practical summary that helps developers
learn GitHub faster. Mention the source of every update derived from the Blog or
Changelog or Awesome Copilot workflows.

Use the configured pull-request safe output to open a pull request for Mona to
review. Include a concise summary of the changes and source links in the pull-request
description.

Do not push or commit directly to `main`. Do not change any file other than
`site/content/github-info.md`. If the sources contain no meaningful update for the
page, make no changes and report that no pull request is needed.
