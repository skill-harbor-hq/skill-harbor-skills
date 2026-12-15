<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: azure-support
description: "Decide whether a problem is yours or Azure's, then escalate only with your exact approval."
---

# Azure Support

Azure Support runs a support session that decides whether a problem is customer-side, Azure-side or inconclusive, and escalates only with the user's approval. It activates when someone wants Azure support, asks whether Azure is down or at fault, wants to open a support ticket, or is stuck after troubleshooting has stalled, with failures such as a stuck operation, a capacity error or an internal server error. It orchestrates rather than repeating diagnosis covered by other skills: runtime errors, logs and metrics go to azure-diagnostics, and quota or capacity questions go to azure-quotas, both in the separate azure plugin.

The session confirms the subscription and resources in scope before any Azure call and stays read-only, then checks Service Health events and Resource Health for each affected resource before deep-diving. Every answer on the platform-signal checklist cites evidence or is marked unknown, and the decision states p_microsoft, a 0 to 100 score for the likelihood that only Microsoft can resolve it, against an escalation threshold that defaults to 50, with both risks of raising or lowering it explained. A session record is kept only with the user's OK, by default outside any repository, appended through scripts that redact secrets at write time and chain entries with timestamps and SHA-256 hashes. Escalation composes the request in its own words, runs a deterministic secret scan, and shows the exact title, text, severity, classification and contact details for...

- Listing: https://theskillharbor.com/products/azure-support
- Fiche en français: https://theskillharbor.com/fr/products/azure-support
- Category: Cloud Support
- Price: Free
- Verification: unverified
- Source repo: https://github.com/microsoft/azure-skills

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
