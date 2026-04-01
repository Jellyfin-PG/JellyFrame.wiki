# Theme Manifest Reference

Your `themes.json` is an array of theme entry objects.

## Full example

```json
{
  "id": "my-dark-theme",
  "name": "My Dark Theme",
  "author": "yourname",
  "description": "A clean dark theme with configurable accent color.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["dark", "minimal"],
  "previewUrl": "https://cdn.example.com/my-dark-theme/preview.png",
  "sourceUrl": "https://github.com/yourname/my-dark-theme",
  "cssUrl": "https://cdn.example.com/my-dark-theme/theme.css",
  "vars": [
    {
      "key": "ACCENT_COLOR",
      "name": "Accent Color",
      "description": "Highlights, buttons, and active indicators.",
      "type": "color",
      "default": "#00a4dc"
    },
    {
      "key": "CARD_RADIUS",
      "name": "Card Radius",
      "description": "Corner radius on media cards.",
      "type": "text",
      "default": "6px"
    },
    {
      "key": "ENABLE_BLUR",
      "name": "Frosted Glass",
      "description": "Adds blur effects to dialogs and drawers.",
      "type": "boolean",
      "default": "false"
    }
  ],
  "addons": [
    {
      "id": "blur-addon",
      "name": "Frosted Glass",
      "description": "Backdrop blur on overlays and the navigation drawer.",
      "cssUrl": "https://cdn.example.com/my-dark-theme/addon-blur.css",
      "triggerVar": "ENABLE_BLUR"
    }
  ]
}
```

## Field reference

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Unique slug. Lowercase, hyphens only. |
| `name` | string | ✓ | Display name. |
| `author` | string | | Your name or handle. |
| `description` | string | | One or two sentences. |
| `version` | string | ✓ | Any string. **Changing this busts the cache.** |
| `jellyfin` | string | | Minimum Jellyfin version e.g. `"10.10+"`. Informational only. |
| `tags` | string[] | | Used for filtering in the Marketplace. |
| `previewUrl` | string | | Screenshot shown on the theme card. |
| `sourceUrl` | string | | Link to source code. |
| `cssUrl` | string | ✓ | URL to the base CSS stylesheet. |
| `vars` | ThemeVar[] | | User-configurable variables. |
| `addons` | ThemeAddon[] | | Optional addon stylesheets. |

## ThemeVar fields

| Field | Type | Required | Description |
|---|---|---|---|
| `key` | string | ✓ | `SCREAMING_SNAKE_CASE`. Used as `{{KEY}}` in CSS. |
| `name` | string | ✓ | Label in the configuration dialog. |
| `description` | string | | Helper text below the input. |
| `type` | string | | `"text"` (default), `"number"`, `"color"`, `"boolean"`. |
| `default` | string | | Default value. Always a string. |
| `allowGradient` | boolean | | `color` type only. Allows gradient syntax. |

## ThemeAddon fields

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✓ | Unique slug within the theme. |
| `name` | string | ✓ | Label shown in the configuration dialog toggle. |
| `description` | string | | Helper text next to the toggle. |
| `cssUrl` | string | ✓ | URL to the addon CSS file. |
| `triggerVar` | string | | Key of a `boolean` ThemeVar. Addon is loaded when that var is `"true"`. If omitted, the addon is always loaded. |

## Caching

Theme CSS is cached at:
```
{dataDir}/JellyFrame/themes/{id}__{version}__base__{varsHash}.css
{dataDir}/JellyFrame/themes/{id}--{addonId}__{version}__addon__{varsHash}.css
```

Changing `version` invalidates everything. Changing var values invalidates only the compiled (hash-keyed) files, which are regenerated from the already-cached raw source.
