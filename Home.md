# JellyFrame

**JellyFrame** is a customization and extension framework for [Jellyfin](https://jellyfin.org). It lets you install community-made mods and themes directly from the Jellyfin dashboard, and gives developers a full API for building server-side extensions that run inside Jellyfin itself.

---

## What it does

- **Mods** — inject CSS, browser JavaScript, and server-side scripts into your Jellyfin instance. Enable and configure them from the dashboard without touching any files.
- **Themes** — apply a complete CSS reskin with user-configurable variables and optional addon stylesheets that users toggle on and off.
- **Server mods** — run JavaScript inside Jellyfin via the Jint engine, with access to the library, users, sessions, HTTP, persistent storage, scheduled tasks, cross-mod communication, and inbound/outbound webhooks.

---

## Installation

1. Install the **File Transformation** plugin from the Jellyfin plugin catalogue — JellyFrame uses it to inject CSS and JS into page responses.
2. Install **JellyFrame** from the plugin catalogue (or drop the DLLs into your Jellyfin plugins folder manually).
3. Restart Jellyfin.
4. Open the Jellyfin dashboard → **Mods** or **Themes** in the left-hand menu.

---

## Using mods

1. Go to **Dashboard → Mods → Marketplace**
2. Enter a `mods.json` repository URL and click **Load Mods**
3. Enable the mods you want. Mods with configurable variables will show a configuration dialog.
4. Click **Save & Apply**, then hard-refresh Jellyfin with **Ctrl+Shift+R**

## Using themes

1. Go to **Dashboard → Themes → Marketplace**
2. Enter a `themes.json` repository URL and click **Load Themes**
3. Click **Apply** on a theme. Configure variables and addon toggles in the dialog that opens.
4. Click **Save & Apply**, then hard-refresh Jellyfin with **Ctrl+Shift+R**

Only one theme can be active at a time. Themes and mods stack — your active theme loads first, then mods inject on top of it.

---

## Cache management

JellyFrame caches downloaded assets on disk so Jellyfin doesn't need to reach out to the internet on every page load.

- **Mods** → Dashboard → Mods → Settings → Resource Cache
- **Themes** → Dashboard → Themes → Settings → Theme Cache

Use **Purge** if a mod or theme update isn't appearing after you save. Caches are also automatically invalidated when a mod or theme bumps its `version` field.

---

## For creators

If you want to build your own mods or themes, the full creator documentation is in [`docs/Creator.md`](docs/Creator.md).

It covers:

- [Mod overview and manifest reference](docs/mods/overview.md)
- [Client CSS and browser JS](docs/mods/client-mods.md)
- [Server mods and the full `jf` API](docs/mods/server-mods.md)
- [Permissions](docs/mods/permissions.md)
- [Theme overview and manifest reference](docs/themes/overview.md)
- [Theme variables and addons](docs/themes/addons.md)
- [Hosting and versioning](docs/publishing/hosting.md)
- [Examples](docs/examples/)

---

## Routes exposed by JellyFrame

| Route | Description |
|---|---|
| `GET /JellyFrame/api/health` | Runtime health for all loaded server mods |
| `GET /JellyFrame/api/mods/cache` | Mod cache inventory |
| `POST /JellyFrame/api/mods/cache/purge` | Purge mod cache |
| `GET /JellyFrame/api/themes/cache` | Theme cache inventory |
| `POST /JellyFrame/api/themes/cache/purge` | Purge theme cache |
| `GET /JellyFrame/mods/{modId}/api/{**path}` | Server mod HTTP routes |
| `GET /JellyFrame/mods/{modId}/compiled.css` | Pre-compiled mod CSS |
| `POST /JellyFrame/mods/{modId}/webhooks/{name}` | Inbound mod webhooks |
| `GET /JellyFrame/themes/{themeId}/compiled.css` | Pre-compiled theme CSS |

All admin endpoints require a Jellyfin administrator session. Compiled CSS endpoints are public and anonymous.

---

## Requirements

- Jellyfin **10.10** or newer
- **File Transformation** plugin
- .NET 9 runtime (bundled with Jellyfin)