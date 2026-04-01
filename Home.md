# JellyFrame

A complete customization and extension framework for Jellyfin. Install community mods and themes directly from the Jellyfin dashboard, or build your own with a full server-side JavaScript API.

---

## Installation

JellyFrame requires the **File Transformation** plugin. Install both from the same plugin catalogue in the order below.

**Step 1 — Add the plugin catalogue**

Open your Jellyfin dashboard, go to **Administration → Plugins → Repositories**, click **Add**, and enter:

```
https://raw.githubusercontent.com/Jellyfin-PG/JellyFrame/main/manifest.json
```

**Step 2 — Install File Transformation**

Go to **Administration → Plugins → Catalogue**, find **File Transformation**, and install it.

**Step 3 — Install JellyFrame**

Still in the Catalogue, find **JellyFrame** and install it.

**Step 4 — Restart Jellyfin**

Restart your Jellyfin server. After restarting, **Mods** and **Themes** will appear in the left-hand dashboard menu.

---

## Using mods

1. Go to **Dashboard → Mods → Marketplace**
2. Enter a `mods.json` repository URL and click **Load Mods**
3. Enable the mods you want — mods with configurable options show a settings dialog
4. Click **Save & Apply**, then hard-refresh with **Ctrl+Shift+R**

## Using themes

1. Go to **Dashboard → Themes → Marketplace**
2. Enter a `themes.json` repository URL and click **Load Themes**
3. Click **Apply** on a theme — configure variables and addons in the dialog
4. Click **Save & Apply**, then hard-refresh with **Ctrl+Shift+R**

Only one theme can be active at a time. The active theme loads first, then mods inject on top.

---

## Cache management

- **Mods** → Dashboard → Mods → Settings → Resource Cache
- **Themes** → Dashboard → Themes → Settings → Theme Cache

Use **Purge** if an update isn't appearing. Caches also invalidate automatically when a mod or theme bumps its `version` field.

---

## Troubleshooting

**Mods or Themes menu entries are missing** — make sure both File Transformation and JellyFrame are installed and Jellyfin has been fully restarted.

**An update isn't showing** — purge the cache from the Settings tab and hard-refresh with Ctrl+Shift+R.

**A server mod isn't loading** — check the Jellyfin log for `[JellyFrame]` entries. Missing permissions or unmet dependencies are logged with a clear explanation.

---

## Requirements

| | |
|---|---|
| Jellyfin | 10.10 or newer |
| File Transformation plugin | Latest |
| .NET runtime | 9.0 (bundled with Jellyfin) |

---

## Building mods and themes

See the [Creator Docs](Creator-Docs) for the full guide to building your own mods and themes.
