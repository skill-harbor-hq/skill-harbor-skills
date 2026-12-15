<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: firebase-app-hosting-basics
description: "Deploy and manage full-stack SSR apps (Next.js, Angular) on Firebase App Hosting, from..."
---

# Firebase App Hosting Basics

Honest caveats: App Hosting requires the Firebase project to be on the Blaze (pay-as-you-go) billing plan — upgrade happens in the console, outside the agent; this skill is an entry point whose deeper details live in the repo's reference files, not a complete reference on its own. Update (October 2026): upstream rewrote the secrets step as explicit shell commands — the agent now creates the backend if needed, then pipes the secret value you provide into `apphosting:secrets:set`, which writes it into your own project's Cloud Secret Manager, and grants the backend access; the firebase.json ignore list also gained `.next` and `.vercel`. The regenerated install prompt spells all of this out before anything is installed. Skill Harbor never reviews the code, review it yourself before use.

- Listing: https://theskillharbor.com/products/firebase-app-hosting-basics
- Fiche en français: https://theskillharbor.com/fr/products/firebase-app-hosting-basics
- Category: DevOps
- Price: Free
- Verification: unverified
- Source repo: https://github.com/firebase/agent-skills/blob/main/skills/firebase-app-hosting-basics/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
