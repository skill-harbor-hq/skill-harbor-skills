<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: xahau-muse-skill
description: "Let your Muse use Xahau apps — you approve every transaction on your phone"
---

# Xahau Muse Skill

It lets your Muse interact with the Xahau network: send XAH payments, manage trustlines, mint URITokens, claim the monthly reward. Safety-first design: the skill can only propose transactions — nothing moves until you tap approve in the Xaman app on your phone, testnet is the default network, and no wallet seed ever touches the skill. Crypto caution: real funds are at stake on mainnet — start on testnet and review every proposal before approving.

Update December 20, 2026: Skill Harbor regenerated the install prompt at current HEAD, skill version 0.3.3. The old listing pinned a v0.1.0 commit while its fingerprint matched a different file, so a fresh install blocked on its own integrity check. Disclosed in full now: the payload path needs your own Xaman dev-console app credentials in the environment variables XAMAN_API_KEY and XAMAN_API_SECRET, never in a file or in chat, with the Xaman phone tap as the real approval and testnet as the default network. IOU reward claims pay in an IOU through a programme Hook and need a trustline to the claim currency issuer. PWALoader publishes a small HTML page, at most 4096 bytes, publicly on the ledger through an AccountSet carrying only the AppLoader field, at base fee plus 1 drop per byte, and end-to-end publish through Xaman is unverified upstream. A separate external companion, One Xahau, exposes an MCP server at https://onexah.io/mcp with 47 tools, 17 read and 30 draft, covering DeFi (AMM, lending, perps); connecting is optional, the...

- Listing: https://theskillharbor.com/products/xahau-muse-skill
- Fiche en français: https://theskillharbor.com/fr/products/xahau-muse-skill
- Category: Finance
- Price: Free
- Verification: unverified
- Source repo: https://github.com/terramike/xahau-muse-skill

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
