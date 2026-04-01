# jf.rpc

Synchronous request/reply communication between loaded server mods.

**Permission required:** `rpc`

Unlike `jf.bus` (fire-and-forget broadcast), `jf.rpc` is a direct call to a specific mod that waits for a reply.

## Methods

### `jf.rpc.handle(method, handler)`

Register a method handler. `handler` receives `(payload)` and its return value is sent back to the caller.

```js
jf.rpc.handle('getStatus', function (payload) {
    return {
        ok: true,
        count: parseInt(jf.store.get('count') || '0', 10),
        requestedBy: payload && payload.callerId
    };
});
```

### `jf.rpc.unhandle(method)`

Remove a registered handler.

### `jf.rpc.call(targetModId, method, payload?, timeoutMs?)` → RpcResult

Call a method on another loaded mod. Blocks until the target responds or times out.

- `targetModId` — the `id` of the mod you want to call (must be loaded and have registered the method)
- `method` — the method name to invoke
- `payload` — optional data to send (any serializable value)
- `timeoutMs` — timeout in milliseconds, default 5000

```js
var result = jf.rpc.call('other-mod-id', 'getStatus', { callerId: 'my-mod' }, 3000);

if (result.ok) {
    jf.log.info('Other mod count: ' + result.value.count);
} else {
    jf.log.warn('RPC failed: ' + result.error);
}
```

**RpcResult:**

| Field | Type | Description |
|---|---|---|
| `ok` | boolean | `true` if the call succeeded |
| `value` | any | The return value from the handler |
| `error` | string | Error message if `ok` is `false` |

### `jf.rpc.methods()` → string[]

Returns the method names registered by this mod.

## Mod setup for RPC

The calling mod must declare `"rpc"` in permissions. The receiving mod must also declare `"rpc"`. The calling mod should declare `"requires": ["target-mod-id"]` so the target is guaranteed to be loaded first.

**Mod A (handler):**
```json
{
  "id": "mod-a",
  "permissions": ["rpc", "store"]
}
```
```js
jf.rpc.handle('ping', function (payload) {
    return { pong: true, time: new Date().toISOString() };
});
```

**Mod B (caller):**
```json
{
  "id": "mod-b",
  "permissions": ["rpc"],
  "requires": ["mod-a"]
}
```
```js
jf.routes.get('/ping-a', function (req, res) {
    var result = jf.rpc.call('mod-a', 'ping', { from: 'mod-b' });
    if (!result.ok) return res.status(503).json({ error: result.error });
    return res.json(result.value);
});
```

## Error cases

| Cause | `result.error` |
|---|---|
| Target mod not loaded | `"Target mod 'x' is not loaded"` |
| Method not registered on target | `"Method 'x' not found on mod 'y'"` |
| Handler threw an exception | The exception message |
| Timed out | `"Timeout after Nms"` |
