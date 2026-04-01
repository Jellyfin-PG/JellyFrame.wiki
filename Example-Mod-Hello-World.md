# Example: Hello World Mod

The simplest possible mod — changes the Jellyfin accent color with a user-configurable variable.

## Files needed

```
mods.json
style.css
```

## `style.css`

```css
:root {
    --accent: {{ACCENT_COLOR}};
}

.raised,
.button-submit {
    background: var(--accent) !important;
    color: #fff !important;
}

a,
.emby-tab-button.is-selected {
    color: var(--accent) !important;
}
```

## `mods.json` entry

```json
{
  "id": "hello-world",
  "name": "Hello World",
  "author": "yourname",
  "description": "Changes the Jellyfin accent color.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["color", "minimal"],
  "previewUrl": "",
  "sourceUrl": "",
  "cssUrl": "https://raw.githubusercontent.com/yourname/hello-world/main/style.css",
  "jsUrl": null,
  "serverJs": "",
  "permissions": [],
  "requires": [],
  "vars": [
    {
      "key": "ACCENT_COLOR",
      "name": "Accent Color",
      "description": "The highlight color applied to buttons and links.",
      "type": "color",
      "default": "#e63946"
    }
  ]
}
```

## How to test

1. Host `style.css` on GitHub (or any HTTPS URL)
2. Add the entry to your `mods.json` and host it publicly
3. Open JellyFrame → Mods → Marketplace tab
4. Enter your `mods.json` URL and click Load Mods
5. Enable Hello World, set your color in the configuration dialog, click Save & Apply
6. Hard-refresh Jellyfin with Ctrl+Shift+R

## Next steps

- Add `jsUrl` to inject a browser script
- Add `serverJs` to run code inside Jellyfin
- Add more vars for font family, border radius, etc.
