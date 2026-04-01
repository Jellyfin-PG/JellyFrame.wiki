# jf.cache

In-memory cache scoped to your mod. Data is lost when the mod is reloaded or Jellyfin restarts. Use it for expensive Jellyfin queries or outbound HTTP results that you want to serve quickly without re-fetching on every request.

**No permission required.**

All methods are synchronous. Unlike `jf.store`, values can be any type (objects, arrays, numbers).

## Methods

### `jf.cache.get(key)` → any|null
Returns the cached value or `null` if the key does not exist or has expired.

```js
var snapshot = jf.cache.get('librarySnapshot');
if (!snapshot) {
    snapshot = buildSnapshot();
    jf.cache.set('librarySnapshot', snapshot, 5 * 60 * 1000);
}
```

### `jf.cache.set(key, value, ttlMs?)`
Store a value. `ttlMs` is the time-to-live in milliseconds. If omitted, the entry never expires until `delete` or `clear` is called.

```js
jf.cache.set('userCount', 42, 30000);
jf.cache.set('sessionList', sessions, 10 * 60 * 1000);
jf.cache.set('configFlag', true);
```

### `jf.cache.delete(key)`
Remove a single key immediately.

### `jf.cache.clear()`
Remove all keys.

### `jf.cache.count` → number
The number of currently live (non-expired) entries.

```js
jf.log.info('Cache has ' + jf.cache.count + ' entries');
```

## Pattern: warm cache on start, serve from cache in routes

```js
jf.onStart(function () {
    buildAndCacheStats();
});

function buildAndCacheStats() {
    var movies = jf.jellyfin.getItems({ type: 'Movie', recursive: 'true' }) || [];
    jf.cache.set('stats', { movieCount: movies.length, builtAt: new Date().toISOString() }, 5 * 60 * 1000);
}

jf.routes.get('/stats', function (req, res) {
    var stats = jf.cache.get('stats');
    if (!stats) {
        buildAndCacheStats();
        stats = jf.cache.get('stats');
    }
    return res.json(stats);
});
```
