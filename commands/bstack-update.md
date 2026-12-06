---
name: bstack-update
description: Compare the installed Cursor plugin with its official marketplace listing.
---
Report **Installed version**, **Latest published version**, and **Status**.
Use Cursor's installed plugin record for `bstack-guidance-cursor` and its
fresh official Cursor Marketplace listing for the same plugin and publisher.
A GitHub commit or release, private marketplace listing, and service release ID
are not official marketplace publication evidence.

Use stable major.minor.patch versions. If both versions and their provenance are
verified, report **Update available** when the listing is newer or **Up to date**
when they are equal. Otherwise, use **Update status unverified**, including when
the listing is missing, stale, or older than the installed version. Use
**Unverified** in a version field when it cannot be verified.

Use Cursor's native plugin controls to update. Do not write plugin files, execute
updaters, change account settings, or contact the guidance server to check versions.
