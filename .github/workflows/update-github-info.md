---
name: update-github-info
description: Refresh the GitHub Info page with practical, source-backed updates from GitHub.
intent: Keep the GitHub Info page useful and current with practical developer guidance grounded in official GitHub sources.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - copilot
tools:
  bash: [gh]
  edit:
  web-fetch:
  github:
    mode: gh-proxy
    toolsets: [repos, pull_requests]
safe-outputs:
  create-pull-request:
    max: 1
    base-branch: main
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch
both `https://github.blog/latest/` and `https://github.blog/changelog/` with the
web-fetch tool. Use only verifiable details from those sources, and follow
Mona's editorial guidance: keep updates short and practical, relevant to helping
developers learn GitHub, and cite the source for every Blog or Changelog item.

Update only `site/content/github-info.md`. Preserve its editorial angle and
existing useful themes; refresh the current themes with only recent,
developer-relevant information supported by the fetched sources. Do not invent
dates, features, or links. Check open pull requests for an existing proposal
that already covers the same update before creating another.

If either source cannot be fetched, report the missing evidence and do not
propose a content change. If there is no worthwhile new information, the file
would not materially improve, or an equivalent proposal is already open, call
`noop` with a brief reason. Otherwise, use the configured `create-pull-request`
safe output to open one pull request against `main` for Mona to review. Never
write directly to `main` or use another write path.
