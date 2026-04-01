# CSS Guide for Theme Authors

## Safe selectors

These Jellyfin CSS classes are stable and safe to target:

| Selector | Element |
|---|---|
| `.backgroundContainer`, `.backdropContainer` | Page background |
| `.mainDrawer`, `.navDrawer` | Left navigation sidebar |
| `.mainContentWrapper` | Main content area |
| `.pageTitle`, `.headerTitle` | Page and header headings |
| `.mainHeader` | Top header bar |
| `.headerRight` | Right side of header (search, user icon) |
| `.card .cardBox` | Media card outer wrapper |
| `.cardImageContainer` | Card image area |
| `.cardFooter` | Card text area below image |
| `.cardText` | Card primary text (title) |
| `.cardText-secondary` | Card secondary text (year, subtitle) |
| `.itemsContainer` | Grid container for cards |
| `.raised` | Raised buttons (primary actions) |
| `.button-submit` | Submit/confirm buttons |
| `.emby-input` | Text inputs and selects |
| `.emby-checkbox` | Checkboxes |
| `.itemTabBar`, `.headerTabs` | Tab navigation |
| `.emby-tab-button` | Individual tab buttons |
| `.emby-tab-button.is-selected` | Active tab |
| `.dialogContainer .dialog` | Modal dialogs |
| `.actionSheet` | Bottom action sheets |
| `.popupContainer` | Popup menus |
| `.secondary` | Secondary/muted text |
| `.listItem` | List view rows |

## CSS custom properties pattern

Define all your values in `:root` using `{{VAR}}` substitution, then use `var()` everywhere else. This gives users a single point of control and lets you chain derived values.

```css
:root {
    --jf-accent:      {{ACCENT_COLOR}};
    --jf-bg:          {{BACKGROUND_COLOR}};
    --jf-radius:      {{CARD_RADIUS}};
    --jf-surface:     color-mix(in srgb, var(--jf-bg) 85%, white 15%);
    --jf-border:      rgba(255, 255, 255, 0.08);
    --jf-text:        rgba(255, 255, 255, 0.87);
    --jf-text-muted:  rgba(255, 255, 255, 0.45);
}
```

Use the derived values (like `--jf-surface`) throughout so changing one root var ripples correctly.

## Overriding `!important` rules

Jellyfin uses `!important` in several places. To override those, you need `!important` too:

```css
.backgroundContainer {
    background-color: var(--jf-bg) !important;
}

.raised {
    background: var(--jf-accent) !important;
    color: #fff !important;
}
```

## What to avoid

**Blanket resets** — Jellyfin already sets `box-sizing`, `margin`, and `padding` reset rules. Adding them again can break the layout:

```css
* { box-sizing: border-box; }
```

**Overriding structural `display` values** — Jellyfin's layout depends on specific flex and grid arrangements. Changing `display` on structural elements like `.itemsContainer`, `.cardBox`, or `.mainContentWrapper` usually breaks things badly.

**`@import` inside the main CSS file** — JellyFrame downloads and caches the CSS file as-is. `@import` rules referencing external URLs work in the browser but bypass JellyFrame's caching and var substitution. Put all CSS directly in your file or use addon stylesheets for modular organization.

**Targeting internal Jellyfin component IDs** — IDs like `#itemDetailPage`, `#tvShowsPage` are likely to change between Jellyfin versions. Prefer class selectors.

## Fonts

Import fonts with a `@font-face` block or a URL import at the top of your CSS. Note that `@import` at the top of a CSS file (before any rules) is standard and works fine — it is `@import` inside rules or after non-import declarations that is invalid CSS:

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');

:root {
    --jf-font: 'Inter', sans-serif;
}

body {
    font-family: var(--jf-font);
}
```

## Responsive design

Jellyfin is used on desktop browsers, TV browsers, and mobile. Use media queries to adapt:

```css
@media (max-width: 600px) {
    .card {
        min-width: 120px !important;
    }
}

@media (min-width: 1600px) {
    .mainContentWrapper {
        max-width: 1400px;
        margin: 0 auto;
    }
}
```

## Testing your theme

1. Host your CSS on a public HTTPS URL (GitHub raw, jsDelivr, etc.)
2. Create a `themes.json` with your entry and host it publicly
3. Enter the `themes.json` URL in the JellyFrame Themes tab → Load Themes
4. Apply your theme and use browser DevTools to inspect and iterate
5. Use the Settings tab → Theme Cache → Purge to force a re-download after editing your CSS file (bump `version` in the manifest to invalidate permanently)
