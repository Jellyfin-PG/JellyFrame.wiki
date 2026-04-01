# Theme Variables

Variables let users customize your theme without editing CSS directly. JellyFrame substitutes variable values into your CSS server-side before caching.

## Variable substitution

Write `{{KEY}}` anywhere in your CSS file. JellyFrame replaces every occurrence with the user's saved value (or the `default` if they haven't changed it).

```css
:root {
    --accent:    {{ACCENT_COLOR}};
    --bg:        {{BACKGROUND_COLOR}};
    --radius:    {{CARD_RADIUS}};
}

.raised {
    background: var(--accent) !important;
}

.card .cardBox {
    border-radius: var(--radius);
}
```

## CSS custom properties (auto-generated)

All non-boolean variables are also automatically emitted as CSS custom properties in a `:root {}` block prepended before your stylesheet. The property name is derived from the key:

- `ACCENT_COLOR` → `--accent-color`
- `CARD_RADIUS` → `--card-radius`
- `MY_FONT_SIZE` → `--my-font-size`

This means you can reference your variables as CSS custom properties even in parts of the DOM you can't target directly, and changes propagate automatically.

Boolean variables are **not** emitted as CSS custom properties — they control addon loading only.

## Variable types

### `text`

Free-form string input. Use for CSS values that aren't colors: font families, sizes, spacing, URL strings.

```json
{ "key": "CARD_RADIUS", "type": "text", "default": "6px" }
{ "key": "FONT_FAMILY", "type": "text", "default": "Inter, sans-serif" }
```

```css
.card .cardBox { border-radius: {{CARD_RADIUS}}; }
body { font-family: {{FONT_FAMILY}}; }
```

### `number`

Numeric input. The value is still substituted as a string — include units in your CSS.

```json
{ "key": "SIDEBAR_WIDTH", "type": "number", "default": "240" }
```

```css
.mainDrawer { width: {{SIDEBAR_WIDTH}}px; }
```

### `color`

Color picker. Accepts hex (`#00a4dc`), rgb, rgba, hsl, and hsla. With `"allowGradient": true`, also accepts gradient syntax.

```json
{
  "key": "ACCENT_COLOR",
  "type": "color",
  "default": "#00a4dc",
  "allowGradient": false
}
```

```json
{
  "key": "HEADER_BG",
  "type": "color",
  "default": "linear-gradient(90deg, #1a1a2e, #16213e)",
  "allowGradient": true
}
```

```css
.pageTitle { color: {{ACCENT_COLOR}}; }
.mainHeader { background: {{HEADER_BG}}; }
```

### `boolean`

Toggle switch in the configuration dialog. Used exclusively to control [addon loading](Theme-Addons). Boolean vars are not emitted as CSS custom properties and their `{{KEY}}` substitution resolves to `"true"` or `"false"` (or custom `trueValue`/`falseValue` if defined).

```json
{ "key": "ENABLE_BLUR", "type": "boolean", "default": "false" }
```

## Naming convention

Use `SCREAMING_SNAKE_CASE` for keys. Keep them descriptive — users see the key name in error messages.

| Good | Avoid |
|---|---|
| `ACCENT_COLOR` | `AC` |
| `CARD_CORNER_RADIUS` | `radius` |
| `ENABLE_COMPACT_LAYOUT` | `compact` |

## Defaults

The `default` field is required for a good user experience. A theme without defaults may render incorrectly before the user opens the configuration dialog.

Always choose safe defaults that work with Jellyfin's existing dark theme.
