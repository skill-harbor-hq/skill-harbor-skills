<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: walle
description: "Free macOS disk space by cleaning only what coding agents left behind, with proof first."
---

# walle

walle is disk space and agent-exhaust cleanup on macOS, driven through the walle CLI. It cleans up after coding agents, and only after them: it learns where Claude Code and Codex have worked from their session records, finds exhaust there such as dead git packs, Codex undo-store objects, task worktrees, /tmp scratch, old Claude Code versions and identical files, and ignores anything an agent did not make. Use it when the disk is full or low, when you ask what is eating the disk, or when you hit a no-space-left error.

Every candidate must pass guards before walle will touch it: provably agent output; quiet, meaning nothing anywhere inside was written in the quiet window, 24 hours by default; idle, meaning no process has a file inside open or is sitting in it; unprotected, meaning not on your protect list, with Messages, Mail, Notes, Photos, keychains and iCloud also protected; git, meaning any checkout inside has no uncommitted or unpushed work; writable, meaning not deliberately write-protected; and writer, meaning no git pack or gc running for git exhaust. By default a headless agent review also examines every candidate and can veto it. Candidates are grouped by tier: lossless, regenerable and orphan are safe exhaust, while judgment items might be work and are always asked item by item.

The rules for the agent are strict: never delete files yourself to free space, always go through walle so every removal is guarded and logged in ~/.walle/ledger.jsonl; never clean without...

- Listing: https://theskillharbor.com/products/walle
- Fiche en français: https://theskillharbor.com/fr/products/walle
- Category: macOS utilities
- Price: Free
- Verification: unverified
- Source repo: https://github.com/sidharthrajaram/walle

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
