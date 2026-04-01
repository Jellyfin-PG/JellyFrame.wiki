# Creator Docs

Everything you need to build mods and themes for JellyFrame.

---

## Mods

Mods can combine client CSS, browser JavaScript, and server-side JavaScript. Any combination is valid — CSS-only, server-only, or all three together.

- [Mod Overview](Mod-Overview) — the three mod layers, lifecycle, what users see
- [Mod Manifest](Mod-Manifest) — full `mods.json` field reference, variable substitution, cache keys
- [Client Mods](Mod-Client) — CSS selectors, browser JS, `{{VAR}}` substitution, MutationObserver pattern
- [Server Mods](Mod-Server) — the `jf` global, engine limits, hot reload, dependencies
- [Permissions](Mod-Permissions) — every permission string, what it gates, runtime introspection

---

## Server Mod API

All surfaces available to `server.js` scripts via the `jf` global.

| Surface | Permission | Description |
|---|---|---|
| [jf.routes](API-jf.routes) | none | Register HTTP handlers under your mod's base path |
| [jf.jellyfin](API-jf.jellyfin) | `jellyfin.read` / `jellyfin.write` | Jellyfin library, users, sessions, events |
| [jf.store / jf.userStore](API-jf.store) | `store` | Persistent key-value storage |
| [jf.cache](API-jf.cache) | none | In-memory TTL cache |
| [jf.http](API-jf.http) | `http` | Outbound HTTP requests |
| [jf.scheduler](API-jf.scheduler) | `scheduler` | Interval and cron tasks |
| [jf.bus](API-jf.bus) | `bus` | Cross-mod event bus |
| [jf.webhooks](API-jf.webhooks) | `webhooks` | Inbound and outbound webhooks |
| [jf.rpc](API-jf.rpc) | `rpc` | Synchronous mod-to-mod calls |
| [jf.log](API-jf.log) | none | Structured logging to the Jellyfin log |

---

## Themes

Themes are CSS-only with user-configurable variables and optional addon stylesheets.

- [Theme Overview](Theme-Overview) — how themes work, difference from CSS mods
- [Theme Manifest](Theme-Manifest) — full `themes.json` field reference
- [Theme Variables](Theme-Variables) — variable types, CSS custom properties, naming
- [Theme Addons](Theme-Addons) — trigger vars, conditional stylesheets, ordering
- [CSS Guide](Theme-CSS-Guide) — safe Jellyfin selectors, what to avoid, fonts, responsive design

---

## Publishing

- [Hosting](Publishing-Hosting) — CORS requirements, GitHub raw, jsDelivr, self-hosting
- [Versioning](Publishing-Versioning) — when to bump version, cache invalidation, rolling releases

---

## Examples

- [Hello World Mod](Example-Mod-Hello-World) — minimal CSS mod with one configurable color
- [Server Mod with API](Example-Mod-Server-API) — REST endpoint, library queries, caching
- [Cross-Mod RPC](Example-Mod-Cross-Mod-RPC) — two mods communicating via `jf.rpc` and `jf.bus`
- [Theme with Addons](Example-Theme-With-Addons) — full dark theme with variables and toggle addons
