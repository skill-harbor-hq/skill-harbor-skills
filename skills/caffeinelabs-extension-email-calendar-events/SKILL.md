<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: caffeinelabs-extension-email-calendar-events
description: "Manage events and send iCalendar invitations by email"
---

# Email: Calendar Events

💳 Curated by Skill Harbor — the calendar-events extension for Caffeine AI apps: full CRUD for events/meetings plus iCalendar invitation delivery by email (`sendCalendarEvent` builds and attaches the .ics file per attendee). Includes UUID generation, attendee roles (chair / required / optional), and an admin-gated example with register, update, cancel and list endpoints. Depends on `caffeinelabs-extension-email`. Requires a Caffeine AI Plus or Pro subscription — there is no free tier for this skill. By @caffeinelabs, listed here with credit to its creator. Honest caveats: works only inside a Caffeine AI build (Internet Computer canister + Motoko); the skill states plainly that receiving RSVPs from attendees is not supported yet — invitations go out, replies don't come back. Updated October 20, 2026: the skill is now at version 0.4.1 — invitations go only through the Caffeine mail gateway (the old transport-canister fallback is gone), and sendCalendarEvent returns #err when the platform-injected gateway settings are missing; a failed send never throws. Skill Harbor never reviews the code, review it yourself before use.

- Listing: https://theskillharbor.com/products/caffeinelabs-extension-email-calendar-events
- Fiche en français: https://theskillharbor.com/fr/products/caffeinelabs-extension-email-calendar-events
- Category: Development
- Price: Free
- Verification: unverified
- Source repo: https://github.com/caffeinelabs/skills/blob/main/skills/extension-email-calendar-events/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
