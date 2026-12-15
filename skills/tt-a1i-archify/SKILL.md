<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: tt-a1i-archify
description: "Interactive architecture diagrams that validate themselves"
---

# Archify Diagram Skill for Muse

Turns plain-language system descriptions — or pasted Mermaid flowcharts, sequence diagrams, and state diagrams — into polished, explorable architecture, workflow, sequence, data-flow, and lifecycle/state diagrams delivered as standalone HTML files with inline SVG, dark and light themes, optional trace-motion animation, and export to PNG, JPEG, WebP, SVG, or WebM. It authors from a typed JSON schema with example-driven layout rules, then runs a gated finalize pipeline — showcase validation, strict checks, and a real-browser check — with bounded repair reruns when a gate fails, and it can trace real repository evidence when the diagram must reflect actual code rather than a description. Version 3.3 adds Code Analysis (repository architecture health, coupling, refactoring scope), a Story mode (guided walkthroughs and video over native diagrams), and PR review for pull requests, only when asked; the explainer now offers a page instead of making one unasked. Discovered via skills.sh. Honest note: the full pipeline needs Node.js and the bundled archify CLI that ships with the skill package; the skill is opinionated about process (fresh IDs and wording per diagram, automatic routing first, no preliminary drafts), and without shell access it falls back to hand-placed SVG, which is slower and less validated. Skill Harbor never reviews the code, review it yourself before use. Not verified.

- Listing: https://theskillharbor.com/products/tt-a1i-archify
- Fiche en français: https://theskillharbor.com/fr/products/tt-a1i-archify
- Category: Design
- Price: Free
- Verification: unverified
- Source repo: https://github.com/tt-a1i/archify/blob/main/archify/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
