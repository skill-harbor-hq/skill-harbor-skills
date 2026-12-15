<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: seo-publish
description: "Turn a finished article file into a reviewed pull request on your own site repository."
---

# SEO Publish

SEO Publish is the narrow last step between a finished article file and a Git-backed site built with Next.js, Astro, Hugo, Jekyll or Docusaurus. It does not write or rewrite articles: the input is an existing .md or .mdx file, written by the user or by the optional companion plugin Claude Blog, and the output is a local feature branch with the post committed, then, only after the user says yes, a pushed branch and an open Pull Request. Planning, drafting, rewriting and auditing published pages are routed to other commands named in the skill.

The run starts with a strict preflight: the site repository must be a Git work tree with a clean status, a remote named origin, and a default branch that is read from the remote, validated, and fetched, never guessed. It then detects the framework, content folder and frontmatter schema from the default branch and samples one or two existing posts to adopt their exact field names, date format, extension and image folder. Pre-publish checks cover slug safety and collisions, YAML quoting, avoiding a double H1, MDX safety outside code blocks, and a quality report on title and meta lengths, word count, links, TODO markers and image references, reported without rewriting the prose. The post is written on a seo/<slug> branch cut from the default branch, only checked local images are copied under new names, exactly the written files are staged, and the commit is made locally with a message read from a file. Before any remote write, the user...

- Listing: https://theskillharbor.com/products/seo-publish
- Fiche en français: https://theskillharbor.com/fr/products/seo-publish
- Category: SEO
- Price: Free
- Verification: unverified
- Source repo: https://github.com/agricidaniel/claude-seo

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
