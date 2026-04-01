# jf.bus

A synchronous in-process event bus for communication between loaded server mods.

**Permission required:** `bus`

Events are delivered synchronously to all subscribers in the order they subscribed. The `emit` call blocks until all handlers have returned.

## Methods

### `jf.bus.emit(event, data?)` → number

Emit a named event. Returns the number of handlers invoked across all mods.

```js
var count = jf.bus.emit('my-mod:item-processed', {
    itemId: '123',
    result: 'ok'
});
jf.log.info(count + ' handler(s) received the event');
```

Use reverse-DNS style event names to avoid collisions: `your-mod-id:event-name`.

### `jf.bus.on(event, handler)` → string

Subscribe to a named event. Returns a subscription ID. The handler receives `(data, fromModId)`.

```js
var subId = jf.bus.on('other-mod:heartbeat', function (data, fromMod) {
    jf.log.info('Heartbeat from ' + fromMod + ': ' + JSON.stringify(data));
});
jf.store.set('heartbeatSubId', subId);
```

### `jf.bus.off(subscriptionId)`

Unsubscribe a specific handler.

```js
jf.bus.off(subId);
```

### `jf.bus.offAll()`

Unsubscribe all handlers registered by this mod. Always call this in `jf.onStop`.

```js
jf.onStop(function () {
    jf.bus.offAll();
});
```

## Triggering bus events from an HTTP route

```js
jf.routes.post('/broadcast', function (req, res) {
    var body = req.body;
    if (!body || !body.event) return res.status(400).json({ error: 'event required' });

    var count = jf.bus.emit(String(body.event), body.data || {});
    return res.json({ ok: true, event: body.event, handlers: count });
});
```

## Pattern: mod-to-mod communication

**Mod A (publisher):**
```js
jf.scheduler.interval(60000, function () {
    jf.bus.emit('mod-a:tick', { time: new Date().toISOString() });
});
```

**Mod B (subscriber) — must declare `"bus"` in permissions and `"requires": ["mod-a"]`:**
```js
jf.onStart(function () {
    jf.bus.on('mod-a:tick', function (data) {
        jf.log.info('Received tick from mod-a: ' + data.time);
    });
});
```
