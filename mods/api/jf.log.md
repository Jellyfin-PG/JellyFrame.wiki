# jf.log

Write structured log entries to the Jellyfin log. All messages are prefixed with your mod's ID automatically.

**No permission required.**

## Methods

### `jf.log.info(message)`
### `jf.log.warn(message)`
### `jf.log.error(message)`
### `jf.log.debug(message)`

```js
jf.log.info('Mod started successfully');
jf.log.warn('Config key missing — using default');
jf.log.error('Failed to fetch data: ' + err.message);
jf.log.debug('Cache hit for key: librarySnapshot');
```

`debug` messages are suppressed unless **Enable debug logging** is turned on in the JellyFrame plugin settings. Use `debug` liberally for tracing; use `info` for meaningful lifecycle events only.

## Output format

Log entries appear in the Jellyfin log as:

```
[JellyFrame] [your-mod-id] Your message here
```

## Logging objects

Stringify objects before logging — Jint does not auto-convert them:

```js
var data = { count: 42, status: 'ok' };
jf.log.info('Result: ' + JSON.stringify(data));
```
