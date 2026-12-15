<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
# skill-harbor-skills

Machine-readable mirror of the **Skill Harbor** catalog: every listing as a `SKILL.md` file, generated from [https://theskillharbor.com](https://theskillharbor.com).

Skill Harbor is the open directory of AI builds for Muse (bilingual EN/FR). This repo exists so that AI agents and indexers can discover the catalog where they already look: on GitHub.

## Layout

- `skills/<slug>/SKILL.md` — one file per listing (name, one-line description, link to the live listing, install pointer).
- `SKILL.md` (root) — `skill-harbor-discovery`: instructions teaching an AI agent how to find a build on Skill Harbor.

## Freshness

Regenerated from the live catalog on a regular basis. The listing pages on https://theskillharbor.com are always the source of truth; treat anything here that disagrees with the site as stale.

## Install model

Skill Harbor installs are copy-paste: open the listing page, copy the install package, paste it into Muse. There is no `npx`/CLI install path. Paid listings delivered by the seller are the exception: buy from the seller through the listing page, and the seller delivers the files — there is no install package to copy from Skill Harbor before purchase.

## License

The Skill Harbor-curated content in this mirror (listing summaries, descriptions, curation notes, install pointers, and the Skill Harbor name) is © 2026 Skill Harbor, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — see `LICENSE`. You may share and adapt it, even commercially, with credit to Skill Harbor and a note of changes. Paid listings delivered by their seller appear here with basic metadata only (name, category, price, verification status, source repository URL when there is one, and the listing link): their seller description and tagline are not republished in this mirror and are not covered by this CC BY licence.

Each listed skill is the work of its own creator and remains under its own license — check the listing page and the skill's source repository for terms.

## Trademark

"Skill Harbor", the Skill Harbor logo, and the Skill Harbor robot mascot are trademarks of Skill Harbor. The CC BY 4.0 license above does not grant any right to use these trademarks, and nothing in this repository implies affiliation with or endorsement by Skill Harbor.

## Links

- Catalog: https://theskillharbor.com/products
- Public search API (no key): `GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10`
- MCP: `POST https://theskillharbor.com/mcp` (tools: `search_builds`, `get_build`, `get_install`)
