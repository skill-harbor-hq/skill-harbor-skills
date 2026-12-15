<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: frappe-skills-frappe-app-dev
description: "Run and change Frappe apps with Pilot — migrate, PR test sites, hostname aliases, semgrep scans..."
---

# Frappe full-stack app builder

Selected by Skill Harbor — short listing (the repo states no license, so no content is reproduced): @frappe's Frappe app-development skill, now driven by Pilot. It teaches the agent to run and change Frappe apps through Pilot instead of bench — always --site, pilot start and pilot dev start in the foreground, pilot stop, memory trims that cut an idle bench from about 3.8 GB to about 450 MB — to spin up a test site for a PR (worktree plus gh pr checkout plus pilot dev setup, or a new multi-app bench), to serve a site on another hostname (site port versus Vite port, ignore_csrf back to 0), and to write code to Frappe's rules: whitelist methods with type hints, get_query with ignore_permissions=False in user-facing code, has_permission returning True or False, a semgrep scan of changed files with Frappe's rules, and IntegrationTestCase tests against the real database without mocks. Honest caveats: guidance only — the agent needs a real Frappe bench environment (Frappe/ERPNext install) to execute anything; license not stated by the source repo — short listing with a link only, nothing copied. Skill Harbor never reviews the code, review it yourself before use. Discovered via skills.sh.

- Listing: https://theskillharbor.com/products/frappe-skills-frappe-app-dev
- Fiche en français: https://theskillharbor.com/fr/products/frappe-skills-frappe-app-dev
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/frappe/skills/blob/main/skills/frappe-app-dev/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
