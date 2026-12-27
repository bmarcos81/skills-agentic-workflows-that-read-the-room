---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.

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
  github:
    toolsets: [repos]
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

Read `notes/mona-notes.md` before making changes. Use the GitHub repository API
tool `get_file_contents` to read repository guidance, notes, and reference files;
do not use bash, the GitHub CLI, or other sandboxed commands to read repository
files. Use the `edit` tool to update the target file.

Use `web-fetch` to read:
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Update `site/content/github-info.md` with concise, practical updates for readers.
Include a source link for every item drawn from any source.
Keep existing useful content and avoid unsupported claims; use `noop` when the
sources provide no meaningful new information.

Open a draft pull request for Mona to review, with a title mentioning Mona or
GitHub Info. Submit changes only through `safe-outputs.create-pull-request`;
never write directly to `main`.