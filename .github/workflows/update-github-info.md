---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info site accurate with useful updates grounded in official GitHub sources.
strict: true
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
tools:
  edit:
  web-fetch:
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
engine:
  id: copilot
  copilot-sdk: true
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes and use it to understand the site's audience and existing content.

Web fetch all three sources:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Update only `site/content/github-info.md` with concise, practical, current information supported by the notes and fetched sources. Include source context for updates from each source; do not infer or invent details.

If any source cannot be fetched or there is not enough reliable new information to make a useful update, do not open a pull request; report the blocker or use `noop` with a brief reason. If there are no meaningful changes, use `noop`.

When useful changes are ready, open a draft pull request for Mona to review using the configured `create-pull-request` safe output, with a title that mentions Mona or GitHub Info. Do not write directly to `main`.