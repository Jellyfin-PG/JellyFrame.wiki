# Example: Theme with Variables and Addons

A complete dark theme with three configurable variables and two optional addon stylesheets.

## File structure

```
themes.json
theme.css
addon-blur.css
addon-compact.css
```

## `themes.json` entry

```json
{
  "id": "example-dark-theme",
  "name": "Example Dark Theme",
  "author": "yourname",
  "description": "A minimal dark theme with configurable accent, optional blur, and compact layout.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["dark", "minimal"],
  "previewUrl": "https://cdn.example.com/example-dark-theme/preview.png",
  "sourceUrl": "https://github.com/yourname/example-dark-theme",
  "cssUrl": "https://cdn.example.com/example-dark-theme/theme.css",
  "vars": [
    {
      "key": "ACCENT_COLOR",
      "name": "Accent Color",
      "description": "Highlights, buttons, and active indicators.",
      "type": "color",
      "default": "#00a4dc"
    },
    {
      "key": "BACKGROUND_COLOR",
      "name": "Background Color",
      "type": "color",
      "default": "#101010"
    },
    {
      "key": "ENABLE_BLUR",
      "name": "Frosted Glass Effects",
      "description": "Adds blur to dialogs and the navigation drawer.",
      "type": "boolean",
      "default": "false"
    },
    {
      "key": "ENABLE_COMPACT",
      "name": "Compact Layout",
      "description": "Smaller cards and tighter padding.",
      "type": "boolean",
      "default": "false"
    }
  ],
  "addons": [
    {
      "id": "blur-addon",
      "name": "Frosted Glass",
      "description": "Blur on dialogs, popups, and the sidebar.",
      "cssUrl": "https://cdn.example.com/example-dark-theme/addon-blur.css",
      "triggerVar": "ENABLE_BLUR"
    },
    {
      "id": "compact-addon",
      "name": "Compact Layout",
      "description": "Reduces card sizes and padding.",
      "cssUrl": "https://cdn.example.com/example-dark-theme/addon-compact.css",
      "triggerVar": "ENABLE_COMPACT"
    }
  ]
}
```

## `theme.css`

```css
:root {
    --jf-accent:   {{ACCENT_COLOR}};
    --jf-bg:       {{BACKGROUND_COLOR}};
    --jf-surface:  color-mix(in srgb, var(--jf-bg) 85%, #fff 15%);
    --jf-border:   rgba(255, 255, 255, 0.08);
    --jf-text:     rgba(255, 255, 255, 0.87);
    --jf-muted:    rgba(255, 255, 255, 0.45);
}

.backgroundContainer,
.backdropContainer {
    background-color: var(--jf-bg) !important;
}

.navDrawer,
.mainDrawer {
    background: var(--jf-surface) !important;
    border-right: 1px solid var(--jf-border);
}

.raised,
.button-submit {
    background: var(--jf-accent) !important;
    color: #fff !important;
}

a,
.emby-tab-button.is-selected {
    color: var(--jf-accent) !important;
}

.cardText-secondary,
.secondary {
    color: var(--jf-muted);
}
```

## `addon-blur.css`

Only loaded when `ENABLE_BLUR` is `"true"`.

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

## `addon-compact.css`

Only loaded when `ENABLE_COMPACT` is `"true"`.

```css
.itemsContainer {
    grid-gap: 8px !important;
}

.card {
    min-width: 140px !important;
    max-width: 160px !important;
}

.cardImageContainer {
    height: 100px !important;
}

.cardFooter {
    padding: 4px 6px !important;
}

.cardText {
    font-size: .78em !important;
}
```

## What the user sees

In the JellyFrame Themes configuration dialog, the user sees:

- **Accent Color** — color picker, default blue
- **Background Color** — color picker, default near-black
- **Frosted Glass Effects** — toggle switch (controls blur addon)
- **Compact Layout** — toggle switch (controls compact addon)

Enabling a toggle immediately marks it as pending. Clicking Apply saves the vars and re-generates the compiled CSS endpoint. The browser re-fetches the updated stylesheet automatically via the `?v=` cache buster.
