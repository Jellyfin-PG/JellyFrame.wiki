# jf.store and jf.userStore

Persistent string key-value storage scoped to your mod. Data survives Jellyfin restarts.

**Permission required:** `store`

All methods are synchronous. Values are always strings — serialize objects with `JSON.stringify`.

## jf.store

Scoped to your mod. All mods have their own isolated store — you cannot read another mod's store.

### `jf.store.get(key)` → string|null
Returns the stored value or `null` if the key does not exist.

```js
var val = jf.store.get('myKey');
if (val === null) {
    jf.store.set('myKey', 'initial');
}
```

### `jf.store.set(key, value)`
Store a string value. Creates the key if it does not exist.

```js
jf.store.set('counter', String(parseInt(jf.store.get('counter') || '0', 10) + 1));
```

### `jf.store.delete(key)`
Remove a key.

### `jf.store.clear()`
Remove all keys for this mod.

### `jf.store.keys()` → string[]
Returns all keys in the store.

```js
var keys = jf.store.keys();
jf.log.info('Store has ' + keys.length + ' keys: ' + keys.join(', '));
```

## jf.userStore

Same API as `jf.store` but every value is scoped to a Jellyfin user ID. Use it to persist per-user settings or state.

### `jf.userStore.get(userId, key)` → string|null

```js
var theme = jf.userStore.get(userId, 'preferredTheme') || 'dark';
```

### `jf.userStore.set(userId, key, value)`

```js
jf.userStore.set(userId, 'preferredTheme', 'light');
```

### `jf.userStore.delete(userId, key)`

### `jf.userStore.clear(userId)`
Remove all keys for this user in this mod's store.

### `jf.userStore.keys(userId)` → string[]
Returns all keys stored for a specific user.

### `jf.userStore.users()` → string[]
Returns all user IDs that have at least one key in this mod's user store.

```js
var users = jf.userStore.users();
users.forEach(function (uid) {
    jf.log.info('User ' + uid + ' has ' + jf.userStore.keys(uid).length + ' key(s)');
});
```

## Storing objects

Values must be strings. Serialize with `JSON.stringify` and parse with `JSON.parse`.

```js
var config = { theme: 'dark', fontSize: 14 };
jf.store.set('config', JSON.stringify(config));

var loaded = JSON.parse(jf.store.get('config') || '{}');
jf.log.info('Theme: ' + loaded.theme);
```
