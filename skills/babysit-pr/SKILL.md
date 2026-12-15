<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: babysit-pr
description: "Watch a pull request, fix real review and CI findings, and rebase when needed."
---

# babysit-pr

Many repos have AI review bots. They are helpful, even if they are not always right. Babysit PR starts from that fact: never write your own watcher, polling loop or sleep loop. Use one watcher per PR. In T3 Code, watch_pull_request wakes the agent when checks or comments need attention. Everywhere else, scripts/pr-wait, run from this skill's directory, prints one line per real event and exits 0 when the until condition is met or the PR merges, 1 when it needs action, and 2 on bad input. Its ready mode means required checks green, Greptile or Macroscope reviewed the head, and no unresolved threads. Its green mode means required checks only, and any-change exits on the first event.

This skill does more than watch. It acts only on checks and comments newer than the latest push, verifies every bot finding against the code before changing anything, and separates real breaks from CI flakes. It fixes real review findings and CI failures and pushes those fixes to the PR branch, dismisses false positives or low-value asks with a written reason and resolves their threads, and rebases and pushes when the branch is BEHIND or DIRTY or new base commits touch the PR's files. CodeRabbit is advisory: fix real bugs it catches, but never wait for it or hold a merge on it. Macroscope rules, when present in .macroscope/check-run-agents, are read before replying to a Macroscope finding. Fixes stay small and proven, and if review fixes start growing the PR meaningfully, the skill stops and checks...

- Listing: https://theskillharbor.com/products/babysit-pr
- Fiche en français: https://theskillharbor.com/fr/products/babysit-pr
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/t3dotgg/tstack

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
