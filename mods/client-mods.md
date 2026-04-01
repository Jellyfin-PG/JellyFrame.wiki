# Client Mods (CSS and Browser JS)

Client mods are injected into every Jellyfin page response by the server. The user's browser downloads and executes them on each page load.

## CSS mods (`cssUrl`)

Your stylesheet is fetched, compiled with variable substitution, and inlined into the Jellyfin page inside a `<style data-jellyframe-mods="1">` block.

### Variable substitution

Use `{{KEY}}` anywhere in your CSS. JellyFrame replaces it with the user's saved value before caching.

```css
:root {
    --my-accent: {{ACCENT_COLOR}};
    --my-radius: {{CARD_RADIUS}};
}

.card .cardBox {
    border-radius: var(--my-radius);
    overflow: hidden;
}

.raised, .button-submit {
    background: var(--my-accent) !important;
}
```

### Safe selectors

Jellyfin's CSS classes are stable across versions. Common safe selectors:

| Selector | Targets |
|---|---|
| `.backgroundContainer` | Main page background |
| `.mainDrawer`, `.navDrawer` | Left navigation drawer |
| `.card .cardBox` | Media card container |
| `.cardImageContainer` | Card image area |
| `.cardText`, `.cardText-secondary` | Card text rows |
| `.itemsContainer` | Grid of cards |
| `.raised` | Raised buttons |
| `.button-submit` | Primary action buttons |
| `.emby-input` | Text inputs |
| `.pageTitle`, `.headerTitle` | Page and header titles |
| `.itemTabBar`, `.headerTabs` | Tab navigation bars |

### Specificity tips

Jellyfin uses `!important` in several places. To override those, you often need `!important` too. Scope your rules tightly to avoid unintended side effects:

```css
.myModWrapper .card .cardBox {
    border-radius: 12px;
}
```

Avoid blanket resets like `* { box-sizing: border-box; }` — Jellyfin already sets these and overriding them breaks the layout.

## Browser JS mods (`jsUrl`)

Your script is inlined before `</body>` inside a deduplication guard:

```html
<script data-jellyframe-mods="1">
(function() {
    if (window.__jellyFrameModsLoaded) return;
    window.__jellyFrameModsLoaded = true;

    // your compiled script here

})();
</script>
```

The guard prevents double-execution if the page hot-reloads without a full navigation.

### Available globals

Inside the browser context you have access to everything the Jellyfin web client exposes:

- `ApiClient` — make authenticated API calls to Jellyfin
- `Dashboard` — show loading messages, alerts, and navigate
- `Events` — Jellyfin's internal event system

### Example — add a clock to the header

```js
(function () {
    function addClock() {
        var header = document.querySelector('.headerRight');
        if (!header || document.getElementById('jf-clock')) return;

        var clock = document.createElement('div');
        clock.id = 'jf-clock';
        clock.style.cssText = 'padding:0 12px;font-size:.85em;opacity:.7;display:flex;align-items:center;';
        header.appendChild(clock);

        setInterval(function () {
            clock.textContent = new Date().toLocaleTimeString();
        }, 1000);
    }

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', addClock);
    } else {
        addClock();
    }
})();
```

### Using `{{VAR}}` in browser JS

Variable substitution also works in `jsUrl` files:

```js
var accentColor = '{{ACCENT_COLOR}}';
var showClock   = '{{SHOW_CLOCK}}' === '1';
```

Values are always substituted as raw strings — no quotes are added. If the value could contain special characters, handle that in your code.

### Loading timing

Your script runs after the DOM is ready but Jellyfin uses a single-page app model — elements may not be present at injection time. Use `MutationObserver` or event listeners to detect when the elements you need have been added:

```js
var observer = new MutationObserver(function () {
    var target = document.querySelector('.mainDrawer');
    if (target) {
        observer.disconnect();
        initMyMod(target);
    }
});
observer.observe(document.body, { childList: true, subtree: true });
```
