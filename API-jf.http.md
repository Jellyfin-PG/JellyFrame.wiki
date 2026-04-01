# jf.http

Outbound HTTP client for calling external APIs. All methods are synchronous and block until the response arrives or the request times out.

**Permission required:** `http`

## Methods

### `jf.http.get(url, options?)` → HttpResult
### `jf.http.post(url, body?, options?)` → HttpResult
### `jf.http.put(url, body?, options?)` → HttpResult
### `jf.http.delete(url, options?)` → HttpResult
### `jf.http.patch(url, body?, options?)` → HttpResult

`body` is a string. For JSON bodies, serialize with `JSON.stringify`.

`options` is an object with optional fields:

| Field | Type | Description |
|---|---|---|
| `headers` | object | Additional request headers as key→string |
| `timeout` | number | Timeout in milliseconds. Default: 30000. |

## HttpResult

| Field | Type | Description |
|---|---|---|
| `ok` | boolean | `true` if status is 200–299 |
| `status` | number | HTTP status code |
| `body` | string | Response body as a string |

There is no built-in `.json()` method on the result — parse the body yourself:

```js
var result = jf.http.get('https://api.example.com/data');
if (!result.ok) {
    jf.log.error('Request failed: ' + result.status);
    return res.status(502).json({ error: 'Upstream failed' });
}
var data = JSON.parse(result.body);
```

## Examples

### GET with query parameters

```js
var resp = jf.http.get(
    'https://geocoding-api.open-meteo.com/v1/search?name=London&count=1&format=json'
);
if (resp.ok) {
    var geo = JSON.parse(resp.body);
    jf.log.info('Lat: ' + geo.results[0].latitude);
}
```

### POST JSON

```js
var resp = jf.http.post(
    'https://hooks.slack.com/services/YOUR/WEBHOOK/URL',
    JSON.stringify({ text: 'Hello from JellyFrame!' }),
    { headers: { 'Content-Type': 'application/json' }, timeout: 5000 }
);
jf.log.info('Slack status: ' + resp.status);
```

### GET with auth header

```js
var resp = jf.http.get(
    'https://api.github.com/user',
    { headers: { 'Authorization': 'token ' + jf.vars['GITHUB_TOKEN'] } }
);
```

## Caching outbound requests

Combine with `jf.cache` to avoid hitting rate limits:

```js
function fetchWeather(city) {
    var key = 'weather:' + city;
    var cached = jf.cache.get(key);
    if (cached) return cached;

    var resp = jf.http.get('https://wttr.in/' + encodeURIComponent(city) + '?format=j1');
    if (!resp.ok) return null;

    var data = JSON.parse(resp.body);
    jf.cache.set(key, data, 10 * 60 * 1000);
    return data;
}
```
