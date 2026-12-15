<!-- AUTO-GENERATED from the Skill Harbor catalog. Do not edit by hand. -->
---
name: clean-your-phone
description: "Debloat an Android phone step by step, only with your approval."
---

# Clean Your Phone

Clean Your Phone guides a possibly non-technical owner through cleaning up a smartphone: removing apps, services and components that are useless, intrusive or dangerous, without ever removing anything the owner or the phone needs. On Android it works over ADB without root, and yes, it does remove software from the phone: approved packages are uninstalled for the main user or disabled, using only the reversible commands pm uninstall --user 0 and pm disable-user --user 0. On iPhone there is no ADB equivalent, so it switches to a privacy review instead of the removal phases.

The session runs in phases, one step at a time in the user's language. An interview covers the model, who uses the phone, daily apps and functions that must not disappear. A backup is blocking: nothing continues until the user confirms it is done. Then USB debugging is enabled with the exact path for the brand, a read-only scan covers 100 percent of installed packages plus security hot spots such as device admins, accessibility services, notification listeners, VPNs and sideloaded apps, and a complete Remove, Keep or Ask table explains every app with the risk if removed. Removal happens only after an explicit yes on the final list, in groups, through a script that writes a log and a restore script for every change, with a check after each group that the phone and launcher still respond. A second scan after reboot, a final test checklist with the user (calls, SMS, camera, banking and ID apps, payments...

- Listing: https://theskillharbor.com/products/clean-your-phone
- Fiche en français: https://theskillharbor.com/fr/products/clean-your-phone
- Category: Phone cleanup
- Price: Free
- Verification: unverified
- Source repo: https://github.com/Mingo07-dev/Clean_your_phone

## Install with Muse

1. Open the listing page above.
2. Copy the install package from the page.
3. Paste it into Muse and follow the steps there.

Installs on Skill Harbor are copy-paste into Muse, never automatic. Paid listings delivered by the seller are the exception: the seller delivers the files and their installation instructions.

## Discover more builds

- Browse: https://theskillharbor.com/products
- Public search API (no key, read-only): GET https://theskillharbor.com/api/connector/search?q=<keywords>&limit=10
- MCP (POST https://theskillharbor.com/mcp): tools `search_builds`, `get_build`, `get_install`
