# Server Mods

Server mods run inside Jellyfin using the [Jint](https://github.com/sebastienros/jint) JavaScript engine (ES2022 subset). They have no DOM and no `fetch` — instead they use the `jf` API to interact with Jellyfin and the outside world.

## The `jf` global

Every server script has access to a single global object called `jf`. All API surfaces are properties of this object.

```
jf.vars        — user-configured variables
jf.log         — server-side logger
jf.cache       — in-memory TTL cache (mod-scoped)
jf.perms       — permission introspection
jf.routes      — HTTP route handlers
jf.http        — outbound HTTP         [permission: http]
jf.jellyfin    — Jellyfin API          [permission: jellyfin.read / jellyfin.write]
jf.store       — persistent store      [permission: store]
jf.userStore   — per-user store        [permission: store]
jf.scheduler   — intervals and cron    [permission: scheduler]
jf.bus         — cross-mod event bus   [permission: bus]
jf.webhooks    — inbound/outbound      [permission: webhooks]
jf.rpc         — mod-to-mod calls      [permission: rpc]
```

## Lifecycle hooks

```js
jf.onStart(function () {
    jf.log.info('Mod started');
});

jf.onStop(function () {
    jf.scheduler.cancelAll();
    jf.bus.offAll();
    jf.log.info('Mod stopped');
});
```

`onStart` is called once after the script loads and all surfaces are wired. `onStop` is called before the runtime is disposed (on disable, reload, or Jellyfin shutdown). Always clean up schedulers and bus subscriptions in `onStop`.

## Engine limits

| Limit | Value |
|---|---|
| Memory | 64 MB |
| Load timeout | 30 seconds |
| Statement limit | 1,000,000 per execution |
| JS version | ES2022 (no DOM, no fetch) |

## Reading variables

```js
var label = jf.vars['MY_KEY'] || 'default value';
```

`jf.vars` is a plain object populated from the user's saved variable values. It is read-only — writing to it has no effect. Variables are always strings.

## Hot reload

During development you can edit a cached `*__serverjs.js` file in the JellyFrame mods cache directory and JellyFrame will automatically reload that mod's runtime within ~1 second without restarting Jellyfin.

## Dependencies (`requires`)

If your mod depends on another mod being loaded first, declare it:

```json
"requires": ["other-mod-id"]
```

JellyFrame topologically sorts all server mods before loading. If `other-mod-id` is not enabled, your mod will be skipped with a clear log error. If it fails to load, your mod is also skipped.

## Full API reference

See the individual surface pages:

- [`jf.routes`](api/jf.routes.md)
- [`jf.jellyfin`](api/jf.jellyfin.md)
- [`jf.store` and `jf.userStore`](api/jf.store.md)
- [`jf.cache`](api/jf.cache.md)
- [`jf.http`](api/jf.http.md)
- [`jf.scheduler`](api/jf.scheduler.md)
- [`jf.bus`](api/jf.bus.md)
- [`jf.webhooks`](api/jf.webhooks.md)
- [`jf.rpc`](api/jf.rpc.md)
- [`jf.log`](api/jf.log.md)
