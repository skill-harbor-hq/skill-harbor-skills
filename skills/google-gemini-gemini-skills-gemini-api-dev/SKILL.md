<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: google-gemini-gemini-skills-gemini-api-dev
description: "Official Gemini API rules for Gemini 4 — models, Decisions API, text, vision, audio, web grounding"
---

# Gemini API Dev Guide

💳 Curated by Skill Harbor — the official Gemini API skill from Google's own repo: hard rules for developing with Gemini — use the google-genai SDK (`from google import genai`, Python `google-genai >= 3.2.0`, JS/TS `@google/genai >= 3.2.0`), default to `gemini-4-hydrogen` (fast, balanced), with `gemini-4-neon` and `gemini-4-carbon` for frontier reasoning, coding, and research, never use the legacy SDKs (`google-generativeai`, `@google/generative-ai`) or the deprecated `gemini-1.5-*`, `gemini-2.0-*`, and `gemini-2.5-*` models (if one is requested, substitute `gemini-4-hydrogen` and say so), and fetch the matching hosted doc page before writing code — the docs, not the examples, are the source of truth. It covers stateful conversations, response helpers, streaming, the Decisions API (`gemini-decision-1`: calibrated yes/no, choice and rubric scoring), Deep Research and managed agents (Antigravity, custom agents), image, video, and speech generation, the interaction data model, and the Gemini Live API skill; the Interactions API is GA on stable `v1`, while Managed Agents, Decisions and Live need `v1beta`. Honest transparency: its rules override your training data — treat model names and package versions as frozen at the skill's last update, and check Google's docs for the current list; interactions are stored by default (55 days paid tier, 1 day free tier). By @google-gemini, listed here with credit to its creator. Skill Harbor never reviews the code, review it yourself before...

- Listing: https://theskillharbor.com/products/google-gemini-gemini-skills-gemini-api-dev
- Fiche en français: https://theskillharbor.com/fr/products/google-gemini-gemini-skills-gemini-api-dev
- Category: AI
- Price: Free
- Verification: unverified
- Source repo: https://github.com/google-gemini/gemini-skills/blob/main/skills/gemini-api-dev/SKILL.md

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
