<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: azure-appservice-deploy
description: "Deploy your code to Linux Azure App Service, creating billable Azure resources on your own account..."
---

# Azure App Service Deploy

💳 Cost warning first: this skill creates real, billable Azure resources on your own Azure account and subscription. If they are missing, it creates a resource group, an App Service plan (P0v3 Linux by default) and a web app, and a running plan is billed by Microsoft whether or not anyone visits the site. A real charge on your bill is possible from the moment those resources exist, so confirm the subscription, region and plan size, and their price, before any creation step runs.

The workflow is code-only deployment to Linux Azure App Service for Python, Node.js, .NET, Java and PHP apps, such as Flask, Django, FastAPI, Express, ASP.NET Core, Spring Boot, Laravel or Symfony. It resolves context with smart defaults (only the app name is interactive; resource group, plan, region and subscription are derived), detects the framework from the project manifests or an azure.yaml service, then follows the matching guide in its references folder. With an azure.yaml service hosted on App Service it deploys through azd; otherwise it creates the resource group, plan and web app through the Azure CLI, checking quota first, sets the startup command and build setting, and deploys a ZIP for source or a JAR, WAR or EAR for Java. After the deploy command returns it stops and prints the post-deploy message, with no health probe, because App Service needs two to three minutes to warm up.

Limits and prerequisites, honestly: you need an Azure account and subscription you are allowed to spend on...

- Listing: https://theskillharbor.com/products/azure-appservice-deploy
- Fiche en français: https://theskillharbor.com/fr/products/azure-appservice-deploy
- Category: Cloud deployment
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
