# Writing Mods for JellyFrame

JellyFrame lets you distribute frontend mods, backend mods, or full-stack mods (both frontend and backend in one package) through a `mods.json` manifest.

## 1. Manifest Format (`mods.json`)

A `mods.json` file is a JSON array of mod objects. Each mod describes its metadata, files, configurable variables, dependencies, and required server permissions.

```json
[
  {
    "id": "now-playing-banner",
    "name": "Now Playing Banner",
    "author": "YourName",
    "description": "Shows a custom banner for the currently playing item.",
    "version": "1.0.0",
    "jellyfin": ">=10.10.0",
    "tags": ["ui", "playback"],
    "permissions": ["jellyfin.read", "db"],
    "requires": [],
    "vars": [
      {
        "key": "ACCENT_COLOR",
        "name": "Accent Color",
        "description": "Primary highlight color for the banner.",
        "default": "#00a4dc"
      }
    ],
    "files": [
      { "type": "css", "url": "https://example.com/banner.css", "version": "1.0.0" },
      { "type": "ts", "url": "https://example.com/banner.ts", "version": "1.0.0" },
      { "type": "serverts", "url": "https://example.com/server.ts", "version": "1.0.0" }
    ]
  }
]
```

### Supported `files[].type` Values

Frontend targets (run in the user's browser):
- `css`: Stylesheet injected into the page via `/JellyFrame/assets/mods.css`.
- `js`: Client JavaScript bundled into `/JellyFrame/assets/mods.js`.
- `ts`: Client TypeScript transpiled to JavaScript and bundled into `/JellyFrame/assets/mods.js`.
- `wasm`: Client WebAssembly binary served at `/JellyFrame/mods/{modId}/wasm/{fileName}` with `Content-Type: application/wasm`.

Backend targets (run on the Jellyfin server):
- `server` or `serverjs`: Server JavaScript executed in Jint.
- `serverts`: Server TypeScript transpiled to JavaScript and executed in Jint.
- `serverpy` or `python`: Server Python 3 executed in IronPython.
- `servercs` or `serverdll`: Compiled C# `.dll` implementing `IJellyFrameMod`, loaded in an isolated `AssemblyLoadContext`.
- `serverrust`, `servergo`, `serverwasm`, or `wasm`: Compiled WASM/WASI `.wasm` module executed in Wasmtime.

## 2. Frontend Examples

### CSS with Variables

Variables defined in `vars` are substituted using `{{KEY}}` before the CSS or JS/TS file is served.

```css
.jf-banner {
  border-left: 4px solid {{ACCENT_COLOR}};
  padding: 12px 16px;
  background: rgba(20, 20, 24, 0.85);
}
```

### Client TypeScript (`type: "ts"`)

Client scripts are wrapped in an IIFE with a once-per-page load guard (`window.__jellyFrameModsLoaded`). TypeScript interfaces, types, and annotations are stripped automatically.

```ts
interface BannerState {
  title: string;
  active: boolean;
}

function mountBanner(state: BannerState): void {
  if (!state.active) return;
  const el = document.createElement('div');
  el.className = 'jf-banner';
  el.textContent = state.title;
  document.body.appendChild(el);
}

mountBanner({ title: 'JellyFrame Ready', active: true });
```

### Client WebAssembly (`type: "wasm"`)

When any enabled mod includes a `wasm` file, JellyFrame exposes `window.JellyFrame.loadWasm(modId, fileName, imports)`. It resolves paths relative to Jellyfin's web root, so it works on localhost, LAN IPs, and subpath reverse proxies.

```js
window.JellyFrame.loadWasm('my-wasm-mod', 'effect.wasm', {
  env: {
    logValue: function (v) { console.log('From WASM:', v); }
  }
}).then(function (result) {
  result.instance.exports.run();
});
```

## 3. Backend Examples

All backend mods receive access to the `jf` context object (subject to the permissions declared in `permissions`).

### JavaScript (`type: "serverjs"`)

```js
jf.onStart(function () {
  jf.log.info('Movie logger started');

  jf.jellyfin.on('item.added', function (item) {
    if (item.itemType !== 'Movie') return;
    jf.db.table('added_movies').insert({
      itemId: item.itemId,
      name: item.itemName,
      addedAt: new Date().toISOString()
    });
  });

  jf.routes.get('/recent', function (req, res) {
    var rows = jf.db.query('added_movies').orderBy('addedAt', 'desc').limit(10).run();
    res.json({ items: rows });
  });
});

jf.onStop(function () {
  jf.log.info('Movie logger stopped');
});
```

### TypeScript (`type: "serverts"`)

```ts
interface MovieRecord {
  itemId: string;
  name: string;
  addedAt: string;
}

jf.onStart((): void => {
  jf.routes.get('/stats', (req: any, res: any): void => {
    const count: number = jf.db.table('added_movies').count();
    res.json({ totalMoviesLogged: count });
  });
});
```

### Python (`type: "serverpy"`)

Python mods run via IronPython 3. Define `on_start(jf)` and optionally `on_stop()`. Note that IronPython exposes the C# `JellyFrameContext` directly, so methods use PascalCase (or standard Python attribute access).

```python
def on_start(jf):
    jf.Log.Info("Python mod started")
    jf.Cache.Set("py_status", "ready", 60000)

    def on_ping(req, res):
        res.Json({"ok": True, "cached": jf.Cache.Get("py_status")})

    jf.Routes.Get("/ping", on_ping)

def on_stop():
    pass
```

### C# (`type: "servercs"`)

Compile a class library targeting `net9.0` referencing `Jellyfin.Plugin.JellyFrame.dll` (with `Private=false` / `ExcludeAssets=runtime`), and implement `IJellyFrameMod`:

```csharp
using System;
using System.Collections.Generic;
using Jellyfin.Plugin.JellyFrame.Runtime;

namespace MyJellyFrameMod
{
    public class SampleMod : IJellyFrameMod
    {
        private JellyFrameContext _jf;

        public void OnStart(JellyFrameContext jf)
        {
            _jf = jf;
            _jf.Log.Info("C# mod started");

            _jf.Routes.Get("/hello", (req, res) =>
            {
                res.Json(new Dictionary<string, object> { ["message"] = "Hello from C#" });
                return null;
            });

            _jf.Scheduler.Interval(60000, () =>
            {
                _jf.Log.Debug("C# heartbeat");
            });
        }

        public void OnStop()
        {
            _jf?.Log.Info("C# mod stopped");
        }
    }
}
```

### Rust and Go via WASM/WASI (`type: "serverrust"` / `"servergo"`)

Compile to `wasm32-wasip1` (Rust) or `GOOS=wasip1 GOARCH=wasm` (Go) and export `jf_on_start` and `jf_on_stop`. Host functions are imported from the `jf` module.

Rust example:

```rust
#[link(wasm_import_module = "jf")]
extern "C" {
    fn log(ptr: *const u8, len: i32);
    fn kv_set(k_ptr: *const u8, k_len: i32, v_ptr: *const u8, v_len: i32) -> i32;
}

#[no_mangle]
pub extern "C" fn jf_on_start() {
    let msg = b"Rust WASM mod started";
    unsafe {
        log(msg.as_ptr(), msg.len() as i32);
        let k = b"rust_loaded";
        let v = b"true";
        kv_set(k.as_ptr(), k.len() as i32, v.as_ptr(), v.len() as i32);
    }
}

#[no_mangle]
pub extern "C" fn jf_on_stop() {}
```

## 4. Local Development and Hot-Reload

1. Cached mod files live under `{JellyfinDataPath}/JellyFrame/mods/`.
2. Editing any cached `.css`, `.js`, `.ts`, or `.py` file on disk (or via the in-browser code editor on the **Mods** page) automatically invalidates the frontend bundle ETag or reloads the server mod runtime.
3. For server mods, check **Dashboard -> Mods -> Health** or the Jellyfin server log (`[JellyFrame]`) to see load status, registered routes, DB tables, and any script errors.
