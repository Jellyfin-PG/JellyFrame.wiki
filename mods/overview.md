# Mod Overview

A JellyFrame mod is a JSON entry in a `mods.json` manifest file. When a user enables your mod, JellyFrame fetches, compiles, and caches your assets server-side, then injects them into every Jellyfin page response.

## The three layers

### Client CSS (`cssUrl`)

A stylesheet injected into `<head>` on every page load. Use it to restyle the Jellyfin UI. Variable substitution (`{{VAR_KEY}}`) is applied server-side before delivery so users can configure colors, sizes, and other values without touching code.

### Client JS (`jsUrl`)

A browser script injected before `</body>`. Has access to the full Jellyfin browser environment including `ApiClient`, `Dashboard`, and the DOM. Runs in a deduplication guard so it executes only once per page even if the page hot-reloads.

### Server JS (`serverJs`)

A JavaScript file that runs inside Jellyfin on the server via the [Jint](https://github.com/sebastienros/jint) engine. Has no DOM — it uses the `jf` API to interact with Jellyfin's library, expose HTTP routes, persist data, schedule tasks, communicate with other mods, and more.

## Lifecycle

1. User enables your mod in the JellyFrame Marketplace tab
2. On Save, JellyFrame downloads and caches all your assets (CSS, JS, server.js) with variable substitution applied
3. `server.js` is loaded into a Jint runtime. Top-level code runs, then `jf.onStart(fn)` is called
4. On each Jellyfin page load, the compiled CSS and JS are injected into the HTML response
5. When the user disables your mod or changes variables, the cached files are invalidated and re-fetched on next load

## What users see

Each mod appears as a card in the Marketplace tab showing your `previewUrl` image, name, author, description, tags, and permission badges. If your mod has `vars`, users get a configuration dialog when they enable it.

## Mod types at a glance

| Field | Purpose | Can use `{{VAR}}` |
|---|---|---|
| `cssUrl` | Client stylesheet | Yes |
| `jsUrl` | Browser script | Yes |
| `serverJs` | Jellyfin server script | No (use `jf.vars` instead) |

All three fields are optional — a mod can be CSS-only, JS-only, server-only, or any combination.
