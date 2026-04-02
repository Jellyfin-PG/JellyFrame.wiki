<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Mod Manifest Reference</h1>
<p>Your <code>mods.json</code> is an array of mod entry objects. Each entry describes one mod.</p>
<h2>Full example</h2>
<pre><code class="language-json">{
  "id": "my-mod",
  "name": "My Mod",
  "author": "yourname",
  "description": "Short description shown in the marketplace.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["ui", "dark"],
  "previewUrl": "https://cdn.example.com/my-mod/preview.png",
  "sourceUrl": "https://github.com/yourname/my-mod",
  "cssUrl": "https://cdn.example.com/my-mod/style.css",
  "jsUrl": "https://cdn.example.com/my-mod/browser.js",
  "serverJs": "https://cdn.example.com/my-mod/server.js",
  "permissions": ["jellyfin.read", "store"],
  "requires": [],
  "preconnect": [
    "https://fonts.googleapis.com",
    "https://fonts.gstatic.com"
  ],
  "vars": [
    {
      "key": "ACCENT_COLOR",
      "name": "Accent Color",
      "description": "Primary highlight color.",
      "type": "color",
      "default": "#00a4dc"
    },
    {
      "key": "SHOW_CLOCK",
      "name": "Show Clock",
      "description": "Adds a clock widget to the header.",
      "type": "boolean",
      "default": "false",
      "trueValue": "1",
      "falseValue": "0"
    }
  ]
}
</code></pre>
<h2>Field reference</h2>

Field | Type | Required | Description
-- | -- | -- | --
id | string | ✓ | Unique slug. Lowercase, hyphens only. Changing this creates a brand-new mod.
name | string | ✓ | Display name shown in the marketplace.
author | string |   | Your name or handle.
description | string |   | One or two sentences shown on the mod card.
version | string | ✓ | Any string. Changing this busts the server-side cache and forces a fresh download of all assets. Use SemVer (1.0.0) or a date (2024-06-01). Do not use "latest".
jellyfin | string |   | Minimum Jellyfin version e.g. "10.10+". Informational only — not enforced.
tags | string[] |   | Used for filtering in the Marketplace. Keep them short and lowercase.
previewUrl | string |   | Image shown on the mod card. Use a 16:9 or 4:3 screenshot of your mod in action.
sourceUrl | string |   | Link to your source code. Shown as a ↗ button on the card.
cssUrl | string |   | URL to a CSS file injected into every Jellyfin page.
jsUrl | string |   | URL to a JS file injected into every Jellyfin page (browser context).
serverJs | string |   | URL to a server-side JS file run inside Jellyfin via Jint.
permissions | string[] |   | Required permissions for serverJs. See Permissions. Ignored if there is no serverJs.
requires | string[] |   | IDs of other mods that must be enabled and loaded before this one.
preconnect | string[] |   | Origins to preconnect to on page load. See below. Optional.
vars | VarDef[] |   | User-configurable variables. See below.


<h2>Variable substitution</h2>
<p>In your <code>cssUrl</code> and <code>jsUrl</code> files, write <code>{{KEY}}</code> anywhere. JellyFrame replaces it server-side with the user's saved value (or the <code>default</code>) before caching and delivery.</p>
<pre><code class="language-css">:root {
  --accent: {{ACCENT_COLOR}};
}

.raised {
  background: var(--accent) !important;
}
</code></pre>
<p>In <code>serverJs</code>, do not use <code>{{KEY}}</code> — read variables at runtime with <code>jf.vars['KEY']</code>.</p>
<h2>Caching and invalidation</h2>
<p>JellyFrame caches each compiled asset on disk using a key of:</p>
<pre><code>{id}__{version}__{type}__{varsHash}.ext
</code></pre>
<ul>
<li>Changing <code>version</code> invalidates all cached files for the mod unconditionally.</li>
<li>Changing a var value invalidates the var-hash-keyed compiled files.</li>
<li>The raw (uncompiled) source file is re-downloaded whenever the cache is invalidated.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Mod Manifest Reference

Your `mods.json` is an array of mod entry objects. Each entry describes one mod.

## Full example

```json
{
  "id": "my-mod",
  "name": "My Mod",
  "author": "yourname",
  "description": "Short description shown in the marketplace.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["ui", "dark"],
  "previewUrl": "https://cdn.example.com/my-mod/preview.png",
  "sourceUrl": "https://github.com/yourname/my-mod",
  "cssUrl": "https://cdn.example.com/my-mod/style.css",
  "jsUrl": "https://cdn.example.com/my-mod/browser.js",
  "serverJs": "https://cdn.example.com/my-mod/server.js",
  "permissions": ["jellyfin.read", "store"],
  "requires": [],
  "preconnect": [
    "https://fonts.googleapis.com",
    "https://fonts.gstatic.com"
  ],
  "vars": [
    {
      "key": "ACCENT_COLOR",
      "name": "Accent Color",
      "description": "Primary highlight color.",
      "type": "color",
      "default": "#00a4dc"
    },
    {
      "key": "SHOW_CLOCK",
      "name": "Show Clock",
      "description": "Adds a clock widget to the header.",
      "type": "boolean",
      "default": "false",
      "trueValue": "1",
      "falseValue": "0"
    }
  ]
}
```

## Field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Unique slug. Lowercase, hyphens only. Changing this creates a brand-new mod. |
| `name` | string | ✓ | Display name shown in the marketplace. |
| `author` | string | | Your name or handle. |
| `description` | string | | One or two sentences shown on the mod card. |
| `version` | string | ✓ | Any string. **Changing this busts the server-side cache** and forces a fresh download of all assets. Use SemVer (`1.0.0`) or a date (`2024-06-01`). Do not use `"latest"`. |
| `jellyfin` | string | | Minimum Jellyfin version e.g. `"10.10+"`. Informational only — not enforced. |
| `tags` | string[] | | Used for filtering in the Marketplace. Keep them short and lowercase. |
| `previewUrl` | string | | Image shown on the mod card. Use a 16:9 or 4:3 screenshot of your mod in action. |
| `sourceUrl` | string | | Link to your source code. Shown as a ↗ button on the card. |
| `cssUrl` | string | | URL to a CSS file injected into every Jellyfin page. |
| `jsUrl` | string | | URL to a JS file injected into every Jellyfin page (browser context). |
| `serverJs` | string | | URL to a server-side JS file run inside Jellyfin via Jint. |
| `permissions` | string[] | | Required permissions for `serverJs`. See [[Permissions](https://claude.ai/chat/permissions.md)](permissions.md). Ignored if there is no `serverJs`. |
| `requires` | string[] | | IDs of other mods that must be enabled and loaded before this one. |
| `preconnect` | string[] | | Origins to preconnect to on page load. See below. **Optional.** |
| `vars` | VarDef[] | | User-configurable variables. See below. |

## Preconnect

If your mod loads resources from external origins — a font CDN, an icon library, a remote image host — you can declare those origins in `preconnect`. JellyFrame will inject `<link rel="preconnect">` and `<link rel="dns-prefetch">` tags into `<head>` for each origin when your mod is enabled.

```json
"preconnect": [
  "https://fonts.googleapis.com",
  "https://fonts.gstatic.com",
  "https://cdn.jsdelivr.net"
]
```

This results in the following being added to `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="dns-prefetch" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com">
<link rel="dns-prefetch" href="https://fonts.gstatic.com">
```

`preconnect` tells the browser to open the TCP/TLS connection to that origin immediately, before any resource from it is actually requested. `dns-prefetch` is the fallback for browsers that don't support `preconnect` — it resolves the DNS ahead of time at minimum. Together they eliminate the connection handshake latency when your CSS or JS actually fetches from those origins.

**This field is entirely optional.** Omitting it has no effect — no tags are injected and existing behaviour is unchanged. Only declare origins your mod actually loads resources from.

If multiple enabled mods declare the same origin, JellyFrame deduplicates automatically — only one pair of tags is injected per unique origin regardless of how many mods reference it.

## VarDef fields

| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | ✓ | `SCREAMING_SNAKE_CASE`. Referenced as `{{KEY}}` in CSS/JS and `jf.vars.KEY` in server.js. |
| `name` | string | ✓ | Label shown in the configuration dialog. |
| `description` | string | | Helper text shown below the input. |
| `type` | string | | `"text"` (default), `"number"`, `"color"`, `"boolean"`. |
| `default` | string | | Value used when the user has not configured the var. Always a string. |
| `trueValue` | string | | What `{{KEY}}` substitutes when a boolean var is true. Defaults to `"true"`. |
| `falseValue` | string | | What `{{KEY}}` substitutes when a boolean var is false. Defaults to `"false"`. |
| `allowGradient` | boolean | | `color` type only. When `true`, the picker also accepts gradient syntax. |

## Variable substitution

In your `cssUrl` and `jsUrl` files, write `{{KEY}}` anywhere. JellyFrame replaces it server-side with the user's saved value (or the `default`) before caching and delivery.

```css
:root {
  --accent: {{ACCENT_COLOR}};
}

.raised {
  background: var(--accent) !important;
}
```

In `serverJs`, do not use `{{KEY}}` — read variables at runtime with `jf.vars['KEY']`.

## Caching and invalidation

JellyFrame caches each compiled asset on disk using a key of:

```
{id}__{version}__{type}__{varsHash}.ext
```

- Changing `version` invalidates all cached files for the mod unconditionally.
- Changing a var value invalidates the var-hash-keyed compiled files.
- The raw (uncompiled) source file is re-downloaded whenever the cache is invalidated.