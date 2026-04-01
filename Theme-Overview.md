# Theme Overview

A JellyFrame theme is a CSS stylesheet applied globally to Jellyfin. Themes are CSS-only — no JavaScript, no server code. They support user-configurable variables and optional addon stylesheets that users toggle on or off.

## How it works

1. The user selects a theme in the JellyFrame Themes Marketplace tab
2. On Save, JellyFrame downloads and caches the theme's CSS server-side with variable substitution applied
3. Any addon stylesheets whose `triggerVar` boolean is `"true"` are also downloaded and cached
4. A `<link rel="stylesheet">` tag is injected into `<head>` on every Jellyfin page, pointing at `/JellyFrame/themes/{id}/compiled.css?v={hash}`
5. The `?v=` hash changes automatically when the user changes variable values, busting the browser cache

Only one theme can be active at a time.

## Difference from a CSS mod

| | Theme | CSS Mod |
|---|---|---|
| Multiple active at once | No — one only | Yes |
| CSS variable support | Yes | Yes |
| Addon stylesheets | Yes | No |
| Browser JS | No | Yes |
| Server JS | No | Yes |
| Served via | `<link>` tag in `<head>` | `<style>` block before `</body>` |

Use a **theme** when you are building a complete visual reskin of Jellyfin. Use a **CSS mod** when you are adding a targeted styling change on top of whatever theme is active.

## What users see

Each theme appears as a card in the Themes Marketplace tab. When the user clicks Apply on a theme that has vars or addons, a configuration dialog opens immediately. Regular vars show as text/number/color inputs. Boolean vars whose key matches an addon's `triggerVar` render as toggle switches labelled with the addon name.
