<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: clerk-skills-clerk-billing
description: "Monetize a SaaS with Clerk Billing — PricingTable, in-app checkout, plans, seat limits, feature..."
---

# Clerk Billing: subscriptions, plans and plan gating

Curated by Skill Harbor — a short pointer to @clerk's official guide for Clerk Billing subscription management: rendering the PricingTable component and the in-app checkout drawer, configuring subscription plans and seat-limit B2B plans, gating features with `has({ plan })` / `has({ feature })`, programmatic billing config via the CLI, Cache Components auth reads wrapped in `<Suspense>` (with a sibling `loading.tsx` when `auth()` gates a page), and handling billing webhooks (with the important note that Clerk webhook event names differ from Stripe's; full event catalog in `references/billing-webhooks.md`). Honest caveats: no license declared in the repository — license unknown, so this is a short fiche linking to the source, without reusing its content; requires a Clerk account with Billing enabled — the free tier covers development through the shared Clerk development gateway; production payment processing needs a Stripe account; the Billing APIs are still experimental. Skill Harbor never reviews the code, review it yourself before use. Discovered via skills.sh.

- Listing: https://theskillharbor.com/products/clerk-skills-clerk-billing
- Fiche en français: https://theskillharbor.com/fr/products/clerk-skills-clerk-billing
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/clerk/skills/blob/main/skills/clerk-billing/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
