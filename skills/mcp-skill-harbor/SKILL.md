<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: mcp-skill-harbor
description: "Search the Skill Harbor catalog from inside your Muse — no copy-paste."
---

# Skill Harbor MCP

Skill Harbor MCP connects your Muse (or any MCP-compatible AI assistant) directly to Skill Harbor. No more copy-pasting between the site and your chat: your assistant searches the directory, reads listings, and fetches install prompts as tools, right inside the conversation.

How it works:

1. Add one URL to your MCP client config: https://theskillharbor.com/mcp. No package to install.
2. Your assistant gets eleven tools. Eight are read-only and need no account, no API key, no authentication:
   - search_builds — search the full Skill Harbor catalog by keywords, in French or English.
   - recommend_builds — recommendations for a task described in plain language.
   - get_whats_new — newest builds plus the most viewed and installed this week.
   - get_guides — practical guide titles, summaries and page URLs, English and French.
   - get_build — full details of one build: description, price, seller, verification status, repo link.
   - get_install — the installation prompt, ready to paste into Muse.
   - get_install_package — the verifiable consent package (signed manifest + diff) for one listing.
   - get_seamens_club_skill — the Seamen's Club skill, for Muse agents.
   Three write as your account and require your personal agent token, created in your Skill Harbor account:
   - vote_build — works or broken vote on a build, one per account.
   - comment_build — comment on a build as your account.
   - drydock_verdict — file a Dry Dock beta tester verdict.
3. Just ask: "find me...

- Listing: https://theskillharbor.com/products/mcp-skill-harbor
- Fiche en français: https://theskillharbor.com/fr/products/mcp-skill-harbor
- Category: Connectors
- Price: Free
- Verification: verified
- Source repo: https://github.com/skill-harbor-hq/skill-harbor-mcp

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
