<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: copilot-studio-agent-review
description: "Check a Copilot Studio agent for security and build problems before it goes to production."
---

# Copilot Studio Agent Review

Copilot Studio Agent Review answers one question before an agent goes to production: is it safe, well-grounded and well-built enough to publish, and will it deploy to the next environment? It understands an exported solution .zip, an unpacked solution in XML or YAML layout, a Copilot Studio VS Code extension clone with *.mcs.yml files, or a folder mixing those formats. It looks for security risks such as no authentication, maker credentials, hard-coded keys, exposed user tokens, plain HTTP, lowered content moderation, multi-tenant access, web search and custom MCP servers, plus grounding and instruction problems, generative-orchestration quality issues, broken references to topics, flows and connection references, reliability gaps such as error details shown to users or redirect loops, and environment-specific values.

The run combines a deterministic scanner, scripts/agent_scan.py in Python 3.8 or newer using only the standard library, read-only and with no network, and expert triage by the agent. The scanner models settings, instructions, topics, tools, child agents, knowledge and variables, and emits findings with file, line, redacted evidence, rationale, remediation and a Microsoft Learn reference, with Critical, Warning and Info severities. Every Critical and Warning finding is then verified through the scanner viewer, which masks the credentials it recognizes, and decided as confirmed, adjusted or dismissed with a reason. A manual checklist covers what a scanner cannot...

- Listing: https://theskillharbor.com/products/copilot-studio-agent-review
- Fiche en français: https://theskillharbor.com/fr/products/copilot-studio-agent-review
- Category: Developer Tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/github/awesome-copilot

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
