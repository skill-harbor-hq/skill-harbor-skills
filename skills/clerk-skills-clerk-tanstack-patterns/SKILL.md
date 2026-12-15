<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: clerk-skills-clerk-tanstack-patterns
description: "Auth with Clerk in TanStack Start, clerkMiddleware, beforeLoad guards, createServerFn, Vite server..."
---

# Clerk TanStack Start auth patterns

Curated by Skill Harbor, a short pointer to @clerk's official guide for `@clerk/tanstack-react-start`: wiring `clerkMiddleware()` into the Vite server setup, with CSRF protection (`createCsrfMiddleware`) before it, wrapping `<ClerkProvider>` in the root route, the two auth layers (server layer with `createServerFn` + `auth()`, router layer with `beforeLoad` guards that `throw redirect`), and a common-pitfalls table. Updated November 29, 2026: switched from Vinxi to Vite, with CSRF middleware before clerkMiddleware and `VITE_CLERK_PUBLISHABLE_KEY`. Honest caveats: the skill's frontmatter declares MIT, but the repository carries no LICENSE file, so this is a short fiche linking to the source, without reusing its content; needs a Clerk publishable + secret key (free tier); both auth layers are server-executed, client hooks only cover the browser side. Skill Harbor never reviews the code, review it yourself before use. Discovered via skills.sh.

- Listing: https://theskillharbor.com/products/clerk-skills-clerk-tanstack-patterns
- Fiche en français: https://theskillharbor.com/fr/products/clerk-skills-clerk-tanstack-patterns
- Category: Developer tools
- Price: Free
- Verification: unverified
- Source repo: https://github.com/clerk/skills/blob/main/skills/clerk-tanstack-patterns/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
