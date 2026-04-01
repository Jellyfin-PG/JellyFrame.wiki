# Example: Cross-Mod Communication with RPC

Two mods — one exposes an RPC method, the other calls it. Demonstrates `jf.rpc`, `jf.bus`, and the `requires` dependency system.

## Mod A — the provider

Registers an RPC handler and publishes heartbeats on the bus.

### Manifest

```json
{
  "id": "mod-provider",
  "name": "Provider Mod",
  "version": "1.0.0",
  "serverJs": "https://cdn.example.com/mod-provider/server.js",
  "permissions": ["rpc", "bus", "store", "jellyfin.read"],
  "requires": []
}
```

### `server.js`

```js
jf.onStart(function () {
    if (jf.store.get('requestCount') === null) {
        jf.store.set('requestCount', '0');
    }

    jf.rpc.handle('getStats', function (payload) {
        var count = parseInt(jf.store.get('requestCount') || '0', 10) + 1;
        jf.store.set('requestCount', String(count));

        var users = jf.jellyfin.getUsers() || [];
        return {
            requestedBy:  payload && payload.callerId ? payload.callerId : 'unknown',
            totalRequests: count,
            userCount:    users.length,
            time:         new Date().toISOString()
        };
    });

    jf.scheduler.interval(60 * 1000, function () {
        jf.bus.emit('mod-provider:heartbeat', {
            time:     new Date().toISOString(),
            requests: parseInt(jf.store.get('requestCount') || '0', 10)
        });
    });

    jf.log.info('mod-provider ready — RPC method: getStats');
});

jf.onStop(function () {
    jf.scheduler.cancelAll();
    jf.bus.offAll();
    jf.rpc.unhandle('getStats');
});
```

## Mod B — the consumer

Calls the provider via RPC and exposes the result as an HTTP endpoint.

### Manifest

```json
{
  "id": "mod-consumer",
  "name": "Consumer Mod",
  "version": "1.0.0",
  "serverJs": "https://cdn.example.com/mod-consumer/server.js",
  "permissions": ["rpc", "bus"],
  "requires": ["mod-provider"]
}
```

### `server.js`

```js
jf.onStart(function () {
    jf.bus.on('mod-provider:heartbeat', function (data, fromMod) {
        jf.log.info('Heartbeat from ' + fromMod + ': ' + data.requests + ' total requests');
    });

    jf.log.info('mod-consumer ready');
});

jf.onStop(function () {
    jf.bus.offAll();
});

jf.routes.get('/stats', function (req, res) {
    var result = jf.rpc.call('mod-provider', 'getStats', { callerId: 'mod-consumer' }, 3000);

    if (!result.ok) {
        return res.status(503).json({ error: result.error });
    }

    return res.json(result.value);
});
```

## Endpoint

```
GET /JellyFrame/mods/mod-consumer/api/stats
```

**Response:**
```json
{
  "requestedBy": "mod-consumer",
  "totalRequests": 7,
  "userCount": 3,
  "time": "2024-06-01T15:30:00.000Z"
}
```

## Key points

- `mod-consumer` declares `"requires": ["mod-provider"]` — JellyFrame guarantees `mod-provider` is loaded first
- If `mod-provider` is not enabled, `mod-consumer` is skipped at load time with a clear log error
- The RPC call has a 3-second timeout — if `mod-provider` is overloaded or slow, the consumer gets a clean error
- Both mods listen to and emit on `jf.bus` independently — bus events are fire-and-forget and don't require the listener to be registered before the emit
