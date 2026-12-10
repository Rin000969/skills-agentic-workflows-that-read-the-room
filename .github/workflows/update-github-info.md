---
name: update-github-info
description: Proposes practical, source-linked updates to the GitHub Info page.
intent: Keep Mona's GitHub Info page current with concise, useful guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
    - blog.github.com
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    max: 1
    draft: false
    if-no-changes: ignore
    allowed-files:
      - "site/content/github-info.md"
---

# Update GitHub Info

Keep the GitHub Info page useful and current for Mona's readers.

1. Read `notes/mona-notes.md` and the existing `site/content/github-info.md`.
2. Use the `web-fetch` tool to fetch both `https://github.blog/latest/` and
   `https://github.blog/changelog/`. Do not use shell commands or a browser to
   fetch these pages.
3. Identify only new, verifiable updates that are practical for developers and
   relevant to the page's existing themes. Do not repeat existing content or
   infer details that the sources do not support.
4. Update only `site/content/github-info.md`. Keep additions short and
   preserve the page's useful existing content. Link each addition to its
   specific GitHub Blog or Changelog source.
5. If neither source has a relevant, novel update, call `noop` with a brief
   reason. If a required source cannot be fetched or does not provide enough
   evidence, call `report_incomplete` and do not propose an unsupported change.
6. When there is a meaningful update, open one non-draft pull request using the
   configured safe output. Summarize the source-linked changes and state that
   the PR is for Mona's review. Do not merge it or write directly to the
   default branch.
