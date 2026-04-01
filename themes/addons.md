# Theme Addons

Addons are optional extra CSS files that are conditionally included in your theme's compiled output. Users toggle them on and off from the theme configuration dialog.

## How addons work

Each addon has a `triggerVar` field pointing to a boolean ThemeVar. When the user sets that var to `"true"`, the addon's CSS file is downloaded, compiled with variable substitution, and appended after the base theme CSS in the compiled output.

The compiled CSS endpoint (`/JellyFrame/themes/{id}/compiled.css`) always returns:

1. Base theme CSS (with var substitution)
2. Each active addon's CSS in manifest order (with the same var substitution)

When the user toggles an addon off, the cache for that addon's compiled file is invalidated and the endpoint omits it on the next request.

## Defining an addon

In your manifest:

```json
{
  "vars": [
    {
      "key": "ENABLE_BLUR",
      "name": "Frosted Glass Effects",
      "type": "boolean",
      "default": "false"
    }
  ],
  "addons": [
    {
      "id": "blur-addon",
      "name": "Frosted Glass",
      "description": "Adds backdrop-filter blur to dialogs and the navigation drawer.",
      "cssUrl": "https://cdn.example.com/theme/addon-blur.css",
      "triggerVar": "ENABLE_BLUR"
    }
  ]
}
```

The boolean var `ENABLE_BLUR` appears in the configuration dialog as a toggle switch labelled "Frosted Glass". When the user enables it, `addon-blur.css` is included in the compiled output.

## Addon CSS

Addon stylesheets are regular CSS files. They can also use `{{KEY}}` substitution and reference CSS custom properties defined by the base theme.

```css
.dialogContainer .dialog,
.popupContainer,
.actionSheet {
    backdrop-filter: blur(16px) saturate(1.4);
    -webkit-backdrop-filter: blur(16px) saturate(1.4);
    background: rgba(16, 16, 16, 0.75) !important;
    border: 1px solid rgba(255, 255, 255, 0.1);
}

.navDrawer,
.mainDrawer {
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    background: rgba(16, 16, 16, 0.6) !important;
}
```

## Always-on addons

If you omit `triggerVar`, the addon is always included regardless of user settings. Use this for modular CSS you always want separate from the base file for organizational reasons.

```json
{
  "id": "typography-addon",
  "name": "Typography",
  "cssUrl": "https://cdn.example.com/theme/addon-typography.css"
}
```

## Multiple addons with the same trigger var

Multiple addons can share the same `triggerVar`. All of them are included when that var is true.

```json
{
  "addons": [
    { "id": "blur-dialogs",  "cssUrl": "...", "triggerVar": "ENABLE_BLUR" },
    { "id": "blur-drawers",  "cssUrl": "...", "triggerVar": "ENABLE_BLUR" },
    { "id": "blur-cards",    "cssUrl": "...", "triggerVar": "ENABLE_BLUR" }
  ]
}
```

## Addon ordering

Addons are appended in the order they appear in the `addons` array. Later addons have higher specificity and will override earlier ones if they target the same selectors.

## Caching

Each addon is cached independently:

```
{id}--{addonId}__{version}__addon__{varsHash}.css
```

Changing `version` invalidates all addon caches. Changing a var value invalidates only the hash-keyed compiled file for each addon, which is regenerated from the already-cached raw source.
