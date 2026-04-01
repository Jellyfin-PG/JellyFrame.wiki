# Example: Server Mod with a REST API

A server mod that exposes a JSON endpoint returning your Jellyfin library stats. Demonstrates `jf.routes`, `jf.jellyfin`, `jf.cache`, `jf.store`, and `jf.vars`.

## Manifest entry

```json
{
  "id": "library-stats",
  "name": "Library Stats API",
  "author": "yourname",
  "description": "Exposes a REST endpoint with Jellyfin library statistics.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["api", "server", "library"],
  "serverJs": "https://cdn.example.com/library-stats/server.js",
  "permissions": ["jellyfin.read", "store"],
  "requires": [],
  "vars": [
    {
      "key": "INSTANCE_NAME",
      "name": "Instance Name",
      "description": "Label returned in the API response. Useful if you run multiple servers.",
      "type": "text",
      "default": "My Jellyfin"
    }
  ]
}
```

## `server.js`

```js
jf.onStart(function () {
    jf.store.set('startedAt', new Date().toISOString());
    jf.log.info('library-stats started');
    buildSnapshot();
});

jf.onStop(function () {
    jf.log.info('library-stats stopping');
});

function buildSnapshot() {
    var movies   = jf.jellyfin.getItems({ type: 'Movie',   recursive: 'true' }) || [];
    var shows    = jf.jellyfin.getItems({ type: 'Series',  recursive: 'true' }) || [];
    var episodes = jf.jellyfin.getItems({ type: 'Episode', recursive: 'true' }) || [];
    var music    = jf.jellyfin.getItems({ type: 'Audio',   recursive: 'true' }) || [];

    jf.cache.set('snapshot', {
        movies:   movies.length,
        shows:    shows.length,
        episodes: episodes.length,
        music:    music.length,
        builtAt:  new Date().toISOString()
    }, 5 * 60 * 1000);
}

jf.routes.get('/stats', function (req, res) {
    var snapshot = jf.cache.get('snapshot');
    if (!snapshot) {
        buildSnapshot();
        snapshot = jf.cache.get('snapshot');
    }

    return res.json({
        instance:   jf.vars['INSTANCE_NAME'] || 'Jellyfin',
        startedAt:  jf.store.get('startedAt'),
        library:    snapshot
    });
});
```

## Endpoint

```
GET /JellyFrame/mods/library-stats/api/stats
```

**Response:**
```json
{
  "instance": "My Jellyfin",
  "startedAt": "2024-06-01T12:00:00.000Z",
  "library": {
    "movies": 342,
    "shows": 58,
    "episodes": 2104,
    "music": 892,
    "builtAt": "2024-06-01T12:05:00.000Z"
  }
}
```
