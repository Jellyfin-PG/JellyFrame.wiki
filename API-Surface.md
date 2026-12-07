# JellyFrame API Surface Reference

Every server mod and scripted automation receives the `jf` context object. In JavaScript and TypeScript, properties and methods are exposed in camelCase (for example `jf.db.table('x')`). In C# and Python, the underlying `JellyFrameContext` uses PascalCase (for example `jf.Db.Table("x")`).

---

## 1. Core Context & Lifecycle

- `jf.vars`: Dictionary of configured mod variable values (`key -> string`).
- `jf.serverVersion` / `jf.jellyfinVersion`: Running Jellyfin server version string.
- `jf.onStart(fn)`: Registers a startup callback invoked when the mod loads.
- `jf.onStop(fn)`: Registers a cleanup callback invoked when the mod is disabled, reloaded, or stopped.
- `jf.perms.has(permission)`: Returns `true` if the mod declared the given permission.
- `jf.perms.granted()`: Returns `string[]` of all granted permissions.

---

## 2. Permissions

Server mods must declare required permissions in their `permissions` array in `mods.json`. Calling a gated surface without its permission throws `UnauthorizedAccessException`.

| Permission | Surface / Capability |
|---|---|
| `http` | `jf.http` outbound HTTP requests |
| `jellyfin.read` | `jf.jellyfin` read queries (items, users, libraries, tasks) |
| `jellyfin.write` | `jf.jellyfin` write methods (implies `jellyfin.read`) |
| `jellyfin.delete` | `jf.jellyfin` delete methods |
| `jellyfin.tasks` | `jf.jellyfin.runScheduledTask`, `jf.jellyfin.scanLibrary` |
| `jellyfin.refresh` | `jf.jellyfin.refreshMetadata` |
| `jellyfin.livetv` | `jf.jellyfin` Live TV timer creation/management |
| `jellyfin.admin` | `jf.jellyfin` sessions, playback control, user management |
| `store` | `jf.store` and `jf.userStore` |
| `shared-store` | `jf.kv` shared cross-mod key-value store |
| `scheduler` | `jf.scheduler` interval and cron tasks |
| `webhooks` | `jf.webhooks` inbound and outbound webhooks |
| `rpc` | `jf.rpc` cross-mod RPC calls |
| `bus` | `jf.bus` cross-mod event bus |
| `filesystem` | `jf.fs` local filesystem access |
| `os` | `jf.os` native OS commands and system info |
| `db` | `jf.db` private per-mod LiteDB database |
| `db.shared` | `jf.sharedDb` shared cross-mod LiteDB database |

---

## 3. Logging (`jf.log`)

No special permission required.

- `jf.log.info(message, data?)`
- `jf.log.debug(message, data?)`
- `jf.log.warn(message, data?)`
- `jf.log.error(message, data?)`
- `jf.log.getRecent(n = 50)`: Returns recent log entries for this mod.

---

## 4. In-Memory Cache (`jf.cache`)

No special permission required for in-memory caching. Passing `persist = true` uses `jf.store`.

- `jf.cache.set(key, value, ttlMs = 0, persist = false)`
- `jf.cache.get(key)`
- `jf.cache.has(key)`
- `jf.cache.delete(key)`
- `jf.cache.clear()`

---

## 5. Key-Value Stores (`jf.store`, `jf.userStore`, `jf.kv`)

### Mod-Private Store (`jf.store`, requires `store`)
- `jf.store.get(key)`
- `jf.store.set(key, value)`
- `jf.store.delete(key)`
- `jf.store.clear()`
- `jf.store.keys()`

### Per-User Store (`jf.userStore`, requires `store`)
- `jf.userStore.get(userId, key)`
- `jf.userStore.set(userId, key, value)`
- `jf.userStore.delete(userId, key)`
- `jf.userStore.clear(userId)`
- `jf.userStore.keys(userId)`
- `jf.userStore.users()`

### Cross-Mod Shared KV (`jf.kv`, requires `shared-store`)
- `jf.kv.get(key)`
- `jf.kv.set(key, value)`
- `jf.kv.delete(key)`
- `jf.kv.clear()`
- `jf.kv.keys()`

---

## 6. LiteDB Database (`jf.db` and `jf.sharedDb`)

- `jf.db` requires `db` (stored in `{DataPath}/JellyFrame/mods/{modId}/mod.litedb`).
- `jf.sharedDb` requires `db.shared` (stored in `{DataPath}/JellyFrame/jellyframe_shared.litedb`).

### Collection / Table API
- `jf.db.table(name)`: Returns a `DbTable` handle.
  - `insert(row)`: Inserts a document; returns `{ rowsAffected, lastInsertId }`.
  - `upsert(row, options?)`: Pass `{ on: ['col1', 'col2'] }` to match and update existing documents by conflict keys.
  - `find(where?)`: Returns matching documents as an array.
  - `findOne(where?)`: Returns the first matching document or `null`.
  - `all()`: Returns all documents in the collection.
  - `update(where, patch)`: Updates matching documents; returns `{ rowsAffected, lastInsertId }`.
  - `delete(where?)`: Deletes matching documents; returns `{ rowsAffected, lastInsertId }`.
  - `count(where?)`: Returns matching document count.
  - `columns()`: Returns discovered field names from sample documents.
  - `drop()`: Drops the collection.
- `jf.db.tables()`: Lists all collection names.
- `jf.db.hasTable(name)`: Returns `true` if the collection exists.
- `jf.db.dropTable(name)`: Drops a collection.

### `where` Clause Operators
Plain equality: `{ itemId: 'abc' }` or `{ notes: null }`.
Operator objects: `{ rating: { gt: 7, lte: 10 } }`.
Supported operators: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `like`, `in` (array), `between` (2-element array), `isnull` (boolean), `notnull`.

### Fluent Query Builder (`jf.db.query(name)`)
- `.where(where)`
- `.orderBy(column, direction = 'asc')` (`'asc'` or `'desc'`)
- `.limit(n)`
- `.select(columns)` (column string, array of column strings, or `'*'`)
- `.run()`: Executes and returns matching documents.
- `.first()`: Executes with limit 1 and returns the first match or `null`.
- `.count()`: Returns matching document count.

### Transactions, Migrations, and Raw Queries
- `jf.db.transaction(fn)`: Runs `fn()` inside a LiteDB transaction, committing on return or rolling back on throw.
- `jf.db.migrate([{ version: 1, up: fn }, ...])`: Tracks schema version in `__jf_migrations` and runs pending migrations in ascending order.
- `jf.db.exec(sql, params?)`, `jf.db.run(sql, params?)`, `jf.db.queryRaw(sql, params?)`: Executes LiteDB SQL statements (`CREATE TABLE`, `ALTER TABLE`, and `PRAGMA` statements are treated as no-ops for backwards compatibility).

---

## 7. HTTP Client (`jf.http`, requires `http`)

- `jf.http.get(url, options?)`
- `jf.http.post(url, body?, options?)`
- `jf.http.put(url, body?, options?)`
- `jf.http.delete(url, options?)`
- `jf.http.patch(url, body?, options?)`
- `jf.http.fetchAsync(url, options, callback)`

All synchronous methods return `{ ok, status, body, headers }`.

---

## 8. Custom HTTP Routes (`jf.routes`)

Mounted under `/JellyFrame/mods/{modId}/api/...`.

- `jf.routes.basePath`: Base URL prefix for this mod.
- `jf.routes.get(path, handler)`
- `jf.routes.post(path, handler)`
- `jf.routes.put(path, handler)`
- `jf.routes.delete(path, handler)`
- `jf.routes.patch(path, handler)`
- `jf.routes.use(middlewareFn)`: Middleware receives `(req, res, next)`.

Handler receives `(req, res)`:
- `req`: `{ method, path, params, query, headers, body, rawBody }`
- `res`: `res.status(code)`, `res.setHeader(k, v)`, `res.json(obj)`, `res.send(text)`

---

## 9. Scheduler (`jf.scheduler`, requires `scheduler`)

- `jf.scheduler.interval(ms, fn)`: Repeats every `ms` milliseconds (minimum 100ms); returns task ID.
- `jf.scheduler.cron(expr, fn)`: Schedules a 5-field cron expression; returns task ID.
- `jf.scheduler.cancel(id)`: Cancels a scheduled task.
- `jf.scheduler.cancelAll()`: Cancels all tasks owned by this mod.

---

## 10. Webhooks (`jf.webhooks`, requires `webhooks`)

Inbound URL: `/JellyFrame/mods/{modId}/webhook/{name}`.

- `jf.webhooks.register(name, fn)`: Handler receives `(payload, headers)`.
- `jf.webhooks.unregister(name)`
- `jf.webhooks.list()`
- `jf.webhooks.send(url, payload, options?)`: Sends JSON POST (`options` supports `timeout` in ms and `secret` for `X-Hub-Signature-256` HMAC-SHA256).

---

## 11. Event Bus and RPC (`jf.bus`, `jf.rpc`)

### Event Bus (`jf.bus`, requires `bus`)
- `jf.bus.emit(eventName, data?)`
- `jf.bus.on(eventName, fn)`: Handler receives `(data, senderModId)`; returns subscription ID.
- `jf.bus.off(subscriptionId)`
- `jf.bus.offAll()`

### RPC (`jf.rpc`, requires `rpc`)
- `jf.rpc.handle(method, fn)`: Handler receives `(payload)` and returns a value.
- `jf.rpc.unhandle(method)`
- `jf.rpc.call(targetModId, method, payload?, timeoutMs = 5000)`: Returns `{ ok, value, error }`.
- `jf.rpc.methods()`

---

## 12. Filesystem and OS (`jf.fs`, `jf.os`)

### Filesystem (`jf.fs`, requires `filesystem`)
- `readText(path)`, `writeText(path, content)`, `appendText(path, content)`
- `readBytes(path)`, `writeBytes(path, bytes)`
- `readJson(path)`, `writeJson(path, obj)`
- `listDir(path)`, `makeDir(path)`, `copyFile(src, dst, overwrite?)`, `moveFile(src, dst)`
- `deleteFile(path)`, `deleteDir(path, recursive?)`
- `exists(path)`, `isFile(path)`, `isDir(path)`, `stat(path)`
- `resolvePath(path)`, `joinPath(a, b)`

### OS (`jf.os`, requires `os`)
- `jf.os.exec(command, options?)`
- `jf.os.env(name)`, `jf.os.envAll()`
- `jf.os.platform()`, `jf.os.osDescription()`, `jf.os.hostname()`, `jf.os.cpuCount()`, `jf.os.memoryInfo()`

---

## 13. Jellyfin Surface (`jf.jellyfin`)

### Read (`jellyfin.read`)
- `getItem(id, userId?)`, `getItems(query)`, `getItemsByIds(ids, userId?)`, `getItemByPath(path)`
- `getLatestItems(userId, limit = 20)`, `getResumeItems(userId, limit = 10)`
- `getUserLibraries(userId)`, `getUsers()`, `getUser(id)`, `getUserByName(name)`
- `getPlaylists(userId)`, `getCollections(userId?)`, `getLibraries()`, `getItemCount(query)`
- `getGenres(parentId?, userId?)`, `getStudios(parentId?, userId?)`
- `getPerson(name)`, `getPersonItems(name, userId?, itemType?, limit?)`, `getItemPeople(itemId, type?)`, `getPersonDetails(name, userId?, filmographyLimit?)`
- `getNextUp(userId, limit = 20, seriesId?)`, `getSimilarItems(itemId, userId?, limit = 12)`
- `getItemCounts(userId?)`, `getSubtitleProviders()`, `getEncoderVersion()`, `getEncoderInfo()`
- `getActivity(limit = 50, userId?)`, `getScheduledTasks()`, `getDevices(userId?)`
- `getUserData(itemId, userId)`, `getPlaybackInfo(itemId, userId)`
- `getChannels(userId?, limit = 100, startIndex = 0)`, `getPrograms(query, userId?)`, `getRecordings(...)`, `getTimers(...)`, `getSeriesTimers()`, `getLiveTvInfo()`

### Write, Refresh, Tasks, Live TV, and Admin
- `jellyfin.write`: `setImage(itemId, imageType, url)`, `sendWebSocketMessage(sessionId, type, args)`
- `jellyfin.refresh`: `refreshMetadata(itemId, replaceAll = false)`
- `jellyfin.tasks`: `runScheduledTask(taskId)`, `scanLibrary()`
- `jellyfin.livetv`: `createTimer(programId, prePaddingSeconds?, postPaddingSeconds?)`, `createSeriesTimer(...)`
- `jellyfin.admin`: `getSessions()`, `getSessionsForUser(userId)`, `getActiveSessions()`, `sendMessageToSession(sessionId, header, text, timeoutMs = 5000)`, `sendMessageToAllSessions(header, text, timeoutMs = 5000)`, `stopPlayback(sessionId)`, `pausePlayback(sessionId)`, `resumePlayback(sessionId)`, `seekPlayback(sessionId, ticks)`, `playItem(sessionId, itemId)`, `downloadSubtitles(itemId, index)`

### Events (`jf.jellyfin.on(eventName, handler)`, requires `jellyfin.read`)
Supported event names:
- `item.added`, `item.updated`, `item.removed`
- `playback.started`, `playback.progress`, `playback.stopped`
- `session.started`, `session.ended`
- `userdata.saved`
- `task.completed`

---

## 14. WASM Host Import ABI (`jf` module)

Rust and Go mods compiled to `wasm32-wasip1` can import the following functions from module `"jf"`:

- `log(ptr: i32, len: i32)`
- `get_var(key_ptr: i32, key_len: i32, out_ptr: i32, out_max: i32) -> i32`
- `kv_get(key_ptr: i32, key_len: i32, out_ptr: i32, out_max: i32) -> i32` (requires `shared-store`)
- `kv_set(key_ptr: i32, key_len: i32, val_ptr: i32, val_len: i32) -> i32` (requires `shared-store`)
- `db_insert(tbl_ptr: i32, tbl_len: i32, json_ptr: i32, json_len: i32) -> i32` (requires `db`)
- `http_request(url_ptr: i32, url_len: i32, m_ptr: i32, m_len: i32, b_ptr: i32, b_len: i32, out_ptr: i32, out_max: i32) -> i32` (requires `http`)
- `jellyfin_run_task(name_ptr: i32, name_len: i32) -> i32` (requires `jellyfin.tasks`)
