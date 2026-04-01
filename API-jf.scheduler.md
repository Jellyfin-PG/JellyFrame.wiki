# jf.scheduler

Schedule recurring tasks that run inside your mod's runtime.

**Permission required:** `scheduler`

## Methods

### `jf.scheduler.interval(ms, fn)` → string

Runs `fn` every `ms` milliseconds. Returns a task ID that can be passed to `cancel`.

```js
var id = jf.scheduler.interval(5 * 60 * 1000, function () {
    jf.log.debug('Running every 5 minutes');
    rebuildCache();
});
jf.store.set('intervalId', id);
```

### `jf.scheduler.cron(expression, fn)` → string

Runs `fn` on a cron schedule. Uses standard 5-field cron syntax:

```
┌─ minute (0–59)
│ ┌─ hour (0–23)
│ │ ┌─ day of month (1–31)
│ │ │ ┌─ month (1–12)
│ │ │ │ ┌─ day of week (0–6, 0=Sunday)
│ │ │ │ │
* * * * *
```

```js
jf.scheduler.cron('0 * * * *', function () {
    jf.log.info('Top of the hour');
    jf.bus.emit('my-mod:heartbeat', { time: new Date().toISOString() });
});

jf.scheduler.cron('0 3 * * *', function () {
    jf.log.info('3am daily cleanup');
    jf.cache.clear();
});

jf.scheduler.cron('*/15 * * * *', function () {
    jf.log.debug('Every 15 minutes');
});
```

### `jf.scheduler.cancel(id)`

Cancel a specific task by the ID returned from `interval` or `cron`.

```js
jf.scheduler.cancel(id);
```

### `jf.scheduler.cancelAll()`

Cancel all tasks registered by this mod. Always call this in `jf.onStop`.

```js
jf.onStop(function () {
    jf.scheduler.cancelAll();
});
```

### `jf.scheduler.count` → number

The number of active tasks for this mod.

## Full example

```js
var snapshotTaskId;

jf.onStart(function () {
    buildSnapshot();

    snapshotTaskId = jf.scheduler.interval(5 * 60 * 1000, function () {
        buildSnapshot();
    });

    jf.scheduler.cron('0 0 * * *', function () {
        jf.store.set('dailyReset', new Date().toISOString());
        jf.log.info('Daily reset at midnight');
    });

    jf.log.info('Scheduler: ' + jf.scheduler.count + ' active task(s)');
});

jf.onStop(function () {
    jf.scheduler.cancelAll();
});

function buildSnapshot() {
    var items = jf.jellyfin.getItems({ type: 'Movie', recursive: 'true' }) || [];
    jf.cache.set('snapshot', { count: items.length, at: new Date().toISOString() }, 6 * 60 * 1000);
}
```
