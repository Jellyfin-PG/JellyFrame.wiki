# Permissions

Server mods declare the `jf` API surfaces they need in the `"permissions"` array. Attempting to call a surface without declaring its permission throws a descriptive error in the Jellyfin log and returns an error to the calling script.

**Permissions only gate server JS.** Client CSS and browser JS are always injected regardless of what is declared in `permissions`.

## Permission reference

| Permission | Unlocks | `jf` surface |
|---|---|---|
| `http` | Outbound HTTP requests | `jf.http` |
| `jellyfin.read` | Read-only Jellyfin API: items, users, sessions, playlists | `jf.jellyfin` (read methods + events) |
| `jellyfin.write` | Write Jellyfin API: setFavorite, sendMessage, playItem, etc. Implies `jellyfin.read`. | `jf.jellyfin` (write methods) |
| `store` | Persistent key-value storage | `jf.store`, `jf.userStore` |
| `scheduler` | Interval and cron tasks | `jf.scheduler` |
| `webhooks` | Register inbound webhooks, send outbound webhooks | `jf.webhooks` |
| `rpc` | Call and handle cross-mod RPC methods | `jf.rpc` |
| `bus` | Publish and subscribe to the cross-mod event bus | `jf.bus` |

These surfaces are always available without any permission declaration:

- `jf.vars` — read user-configured variable values
- `jf.log` — write to the Jellyfin log
- `jf.cache` — in-memory cache (not persisted)
- `jf.routes` — register HTTP route handlers
- `jf.perms` — introspect the mod's own granted permissions
- `jf.onStart(fn)` / `jf.onStop(fn)` — lifecycle hooks

## Declaring permissions

```json
{
  "id": "my-mod",
  "permissions": ["http", "jellyfin.read", "store"]
}
```

Declare only what your mod actually uses. Users see permission badges on your mod card for each entry — declaring unnecessary permissions reduces trust.

## Runtime introspection

```js
if (jf.perms.has('jellyfin.write')) {
    jf.jellyfin.setFavorite(userId, itemId, true);
} else {
    jf.log.warn('jellyfin.write not granted — skipping favorite');
}

var granted = jf.perms.granted();
jf.log.info('Permissions: ' + granted.join(', '));
```

## Unknown permissions

If you declare a permission string not in the known list, JellyFrame logs a warning at load time and ignores it. It does not cause the mod to fail.
