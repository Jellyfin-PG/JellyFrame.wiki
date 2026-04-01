# jf.webhooks

Register inbound webhook handlers and send outbound webhook calls.

**Permission required:** `webhooks`

## Inbound webhooks

Register named handlers that external services can POST to.

### `jf.webhooks.register(name, handler)`

Registers an inbound webhook. The endpoint is:

```
POST /JellyFrame/mods/{your-mod-id}/webhooks/{name}
```

The handler receives `(payload, headers)` where `payload` is the parsed JSON body (or `null`) and `headers` is a key→string object.

```js
jf.webhooks.register('notify', function (payload, headers) {
    jf.log.info('Webhook received: ' + JSON.stringify(payload));

    var message = payload && payload.message ? String(payload.message) : 'Webhook triggered';
    jf.jellyfin.sendMessageToAllSessions('Notification', message, 8000);
});
```

### `jf.webhooks.unregister(name)`

Remove a registered inbound webhook.

### `jf.webhooks.list()` → string[]

Returns the names of all registered inbound webhooks for this mod.

## Outbound webhooks

### `jf.webhooks.send(url, payload, options?)` → WebhookResult

POST a JSON payload to an external URL. Returns a result object synchronously.

```js
var result = jf.webhooks.send(
    'https://discord.com/api/webhooks/YOUR/WEBHOOK',
    { content: 'New item added to Jellyfin!' },
    { timeout: 5000 }
);

if (!result.ok) {
    jf.log.warn('Webhook failed: ' + result.status);
}
```

**Options:**

| Field | Type | Description |
|---|---|---|
| `secret` | string | If provided, signs the request with `X-Hub-Signature-256: sha256=<hmac>` using HMAC-SHA256. |
| `timeout` | number | Timeout in milliseconds. Default: 10000. |

**WebhookResult:**

| Field | Type | Description |
|---|---|---|
| `ok` | boolean | `true` if status is 200–299 |
| `status` | number | HTTP status code |
| `body` | string | Response body |

## HMAC signing (for secure inbound verification)

When you set a `secret` on an outbound call, JellyFrame adds:

```
X-Hub-Signature-256: sha256=<hex-hmac-sha256-of-body>
```

Receiving services (GitHub-style webhooks, custom receivers) can verify the signature to confirm the request came from your mod.

## Full example — GitHub-style notifier

```js
jf.onStart(function () {
    jf.jellyfin.on('item.added', function (data) {
        var webhookUrl = jf.vars['DISCORD_WEBHOOK_URL'];
        if (!webhookUrl) return;

        jf.webhooks.send(webhookUrl, {
            content: '**New item added:** ' + data.itemName
        }, { timeout: 5000 });
    });

    jf.webhooks.register('ping', function (payload, headers) {
        jf.log.info('Ping received from webhook');
        jf.bus.emit('my-mod:pinged', { time: new Date().toISOString() });
    });
});
```
