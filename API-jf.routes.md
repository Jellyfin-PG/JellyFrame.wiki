# jf.routes

Register HTTP route handlers served under your mod's base path.

**No permission required.** Routes are always available.

Base path: `/JellyFrame/mods/{your-mod-id}/api/`

## Methods

### `jf.routes.get(path, handler)`
### `jf.routes.post(path, handler)`
### `jf.routes.put(path, handler)`
### `jf.routes.delete(path, handler)`
### `jf.routes.patch(path, handler)`

Register a handler for the given HTTP method and path. Paths are relative to the base path. Supports path parameters with `:name` syntax.

```js
jf.routes.get('/hello', function (req, res) {
    return res.json({ message: 'Hello from ' + req.modId });
});

jf.routes.get('/items/:id', function (req, res) {
    var id = req.pathParams['id'];
    return res.json({ id: id });
});
```

## Request object (`req`)

| Property | Type | Description |
|---|---|---|
| `req.method` | string | HTTP method in uppercase (`GET`, `POST`, etc.) |
| `req.path` | string | Full request path |
| `req.query` | object | Query string parameters as key→string |
| `req.headers` | object | Request headers as key→string |
| `req.pathParams` | object | Named path segments from `:name` patterns |
| `req.body` | object\|null | Parsed JSON body for POST/PUT/PATCH. `null` if body is empty or not JSON. |
| `req.modId` | string | Your mod's ID |

## Response object (`res`)

### `res.json(data)`

Respond with JSON. Sets `Content-Type: application/json`.

```js
return res.json({ ok: true, count: 42 });
```

### `res.text(text, contentType?)`

Respond with plain text. Default content type is `text/plain; charset=utf-8`.

```js
return res.text('pong');
return res.text('<h1>Hello</h1>', 'text/html; charset=utf-8');
```

### `res.html(html)`

Respond with an HTML string. Sets `Content-Type: text/html; charset=utf-8`.

```js
return res.html('<html><body><h1>Hello</h1></body></html>');
```

### `res.status(code)`

Set the HTTP status code. Returns the response object for chaining.

```js
return res.status(404).json({ error: 'Not found' });
return res.status(204).text('');
```

### `res.header(key, value)`

Set a response header. Returns the response object for chaining.

```js
return res.header('X-My-Header', 'value').json({ ok: true });
```

## Full example

```js
jf.routes.get('/stats', function (req, res) {
    var type  = req.query['type'] || 'Movie';
    var limit = parseInt(req.query['limit'] || '10', 10);
    var items = jf.jellyfin.getItems({ type: type, recursive: 'true', limit: limit });

    if (!items) return res.status(500).json({ error: 'Query failed' });

    return res.json({ count: items.length, type: type, items: items });
});

jf.routes.post('/data/:key', function (req, res) {
    var key  = req.pathParams['key'];
    var body = req.body;

    if (!body || body.value === undefined) {
        return res.status(400).json({ error: 'value required' });
    }

    jf.store.set(key, String(body.value));
    return res.json({ ok: true, key: key });
});
```
