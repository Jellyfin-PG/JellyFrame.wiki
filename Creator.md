# JellyFrame — Creator Documentation

JellyFrame is a customization and extension framework for Jellyfin. It lets you ship **mods** and **themes** that users can discover and apply from the Jellyfin dashboard without touching any files manually.

## What can you build?

| Type | What it does |
|---|---|
| **Client CSS mod** | Injects a stylesheet into every Jellyfin page |
| **Client JS mod** | Injects a browser script into every Jellyfin page |
| **Server mod** | Runs JavaScript inside Jellyfin via the Jint engine with access to the `jf` API |
| **Theme** | Applies a CSS stylesheet globally with user-configurable variables and optional addon sheets |

A single mod entry can combine all three (CSS + browser JS + server JS). A theme is CSS-only.

## Prerequisites

- Jellyfin 10.10 or newer
- The **File Transformation** plugin installed alongside JellyFrame (handles the index.html injection)
- Your assets hosted over HTTPS with CORS open to `*`

## Quick links

- [Mod overview](mods/overview.md)
- [Mod manifest reference](mods/manifest.md)
- [Server mod API (`jf.*`)](mods/server-mods.md)
- [Theme overview](themes/overview.md)
- [Theme manifest reference](themes/manifest.md)
- [Publishing your work](publishing/hosting.md)
- [Examples](examples/)
