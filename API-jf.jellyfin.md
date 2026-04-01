# jf.jellyfin

Access the Jellyfin library, users, sessions, and playback. All methods are synchronous.

**Permission required:** `jellyfin.read` for read methods, `jellyfin.write` for write methods. Declaring `jellyfin.write` implicitly grants `jellyfin.read`.

## Read methods

### `jf.jellyfin.getItem(id)` → object|null
Returns a single library item by ID.

```js
var movie = jf.jellyfin.getItem('abc123');
jf.log.info(movie.name + ' (' + movie.productionYear + ')');
```

### `jf.jellyfin.getItems(query)` → object[]|null
Query the library. Returns an array of items or `null` on failure.

```js
var movies = jf.jellyfin.getItems({
    type: 'Movie',
    recursive: 'true',
    limit: 20
});
```

Common query fields: `type`, `recursive`, `limit`, `userId`, `parentId`, `sortBy`, `sortOrder`, `filters`.

### `jf.jellyfin.getItemByPath(path)` → object|null
Find an item by its file path.

### `jf.jellyfin.search(term, limit?)` → object[]
Full-text search across the library. `limit` defaults to 20.

```js
var results = jf.jellyfin.search('inception', 5);
```

### `jf.jellyfin.getLatestItems(userId, limit?)` → object[]
Returns the most recently added items for a user. `limit` defaults to 20.

### `jf.jellyfin.getResumeItems(userId, limit?)` → object[]
Returns items the user has partially watched. `limit` defaults to 10.

### `jf.jellyfin.getUsers()` → object[]
Returns all Jellyfin users.

```js
var users = jf.jellyfin.getUsers();
users.forEach(function (u) {
    jf.log.info(u.name + ' — last login: ' + u.lastLoginDate);
});
```

### `jf.jellyfin.getUser(id)` → object|null
Returns a single user by ID.

### `jf.jellyfin.getUserByName(name)` → object|null
Returns a single user by name (case-insensitive).

### `jf.jellyfin.getSessions()` → object[]
Returns all active Jellyfin sessions.

### `jf.jellyfin.getSessionsForUser(userId)` → object[]
Returns all sessions for a specific user.

### `jf.jellyfin.getUserLibraries(userId)` → object[]
Returns the library folders visible to a user.

### `jf.jellyfin.getPlaylists(userId)` → object[]
Returns all playlists for a user.

### `jf.jellyfin.getSubtitleProviders()` → object[]
Returns configured subtitle providers.

### `jf.jellyfin.getEncoderVersion()` → string
Returns the FFmpeg version string.

### `jf.jellyfin.getEncoderInfo()` → object
Returns encoder capability details.

## Write methods

### `jf.jellyfin.setFavorite(userId, itemId, isFavorite)` → boolean
Mark or unmark an item as a favourite for a user.

```js
jf.jellyfin.setFavorite(userId, itemId, true);
```

### `jf.jellyfin.setWatched(userId, itemId, watched)` → boolean
Mark an item as watched or unwatched.

### `jf.jellyfin.refreshLibrary()`
Trigger a library scan.

### `jf.jellyfin.sendMessageToSession(sessionId, header, text, timeoutMs?)`
Send a popup message to a specific session. `timeoutMs` defaults to 5000.

```js
var sessions = jf.jellyfin.getSessions();
jf.jellyfin.sendMessageToSession(sessions[0].id, 'Hello', 'Message text', 8000);
```

### `jf.jellyfin.sendMessageToAllSessions(header, text, timeoutMs?)`
Send a popup message to every active session.

### `jf.jellyfin.stopPlayback(sessionId)`
Stop playback for a session.

### `jf.jellyfin.pausePlayback(sessionId)`
Pause playback for a session.

### `jf.jellyfin.resumePlayback(sessionId)`
Resume playback for a session.

### `jf.jellyfin.seekPlayback(sessionId, positionTicks)`
Seek to a position. `positionTicks` is in 100-nanosecond units (multiply seconds by 10,000,000).

### `jf.jellyfin.playItem(sessionId, itemId)`
Start playing an item on a session.

### `jf.jellyfin.createPlaylist(userId, name, itemIds)` → string
Creates a playlist and returns its ID.

```js
var id = jf.jellyfin.createPlaylist(userId, 'My List', ['id1', 'id2']);
```

### `jf.jellyfin.addToPlaylist(playlistId, itemIds, userId)`
Add items to an existing playlist.

### `jf.jellyfin.downloadSubtitles(itemId, subtitleIndex)`
Download subtitles for a specific stream index.

## Events

Events fire whenever Jellyfin raises the corresponding domain event. No polling involved.

**Requires:** `jellyfin.read`

### `jf.jellyfin.on(event, handler)`

```js
jf.jellyfin.on('item.added', function (data) {
    jf.log.info('New item: ' + data.itemName + ' (' + data.itemId + ')');
});

jf.jellyfin.on('playback.started', function (data) {
    jf.log.info(data.userName + ' started playing ' + data.itemName);
});
```

| Event | Payload fields |
|---|---|
| `item.added` | `itemId`, `itemName`, `userId` |
| `item.updated` | `itemId`, `itemName`, `userId` |
| `item.removed` | `itemId`, `itemName`, `userId` |
| `playback.started` | `sessionId`, `userId`, `userName`, `itemId`, `itemName` |
| `playback.stopped` | `sessionId`, `userId`, `userName`, `itemId`, `itemName`, `positionTicks`, `playedToEnd` |

### `jf.jellyfin.off(event)`
Unsubscribe from an event.
