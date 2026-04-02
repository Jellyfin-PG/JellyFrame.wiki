<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Theme Manifest Reference</h1>
<p>Your <code>themes.json</code> is an array of theme entry objects. Each entry describes one theme.</p>
<h2>Full example</h2>
<pre><code class="language-json">{
  "id": "my-theme",
  "name": "My Theme",
  "author": "yourname",
  "description": "A clean dark theme with customisable accent colour.",
  "version": "1.0.0",
  "jellyfin": "10.10+",
  "tags": ["dark", "minimal"],
  "previewUrl": "https://cdn.example.com/my-theme/preview.png",
  "sourceUrl": "https://github.com/yourname/my-theme",
  "cssUrl": "https://cdn.example.com/my-theme/theme.css",
  "preconnect": [
    "https://fonts.googleapis.com",
    "https://fonts.gstatic.com"
  ],
  "vars": [
    {
      "key": "ACCENT",
      "name": "Accent Colour",
      "description": "Primary highlight colour used throughout the UI.",
      "type": "color",
      "default": "#00a4dc"
    },
    {
      "key": "BLUR_ENABLED",
      "name": "Enable Blur Effects",
      "description": "Applies backdrop blur to overlays and drawers.",
      "type": "boolean",
      "default": "false"
    }
  ],
  "addons": [
    {
      "id": "blur",
      "name": "Blur Effects",
      "description": "Adds backdrop blur to overlays and the main drawer.",
      "cssUrl": "https://cdn.example.com/my-theme/addon-blur.css",
      "triggerVar": "BLUR_ENABLED"
    }
  ]
}
</code></pre>
<h2>Field reference</h2>

Field | Type | Required | Description
-- | -- | -- | --
id | string | ✓ | Unique slug. Lowercase, hyphens only. Changing this creates a brand-new theme.
name | string | ✓ | Display name shown in the theme gallery.
author | string |   | Your name or handle.
description | string |   | One or two sentences shown on the theme card.
version | string | ✓ | Any string. Changing this busts the server-side cache and forces a fresh download. Use SemVer (1.0.0) or a date. Do not use "latest".
jellyfin | string |   | Minimum Jellyfin version e.g. "10.10+". Informational only — not enforced.
tags | string[] |   | Used for filtering in the theme gallery.
previewUrl | string |   | Image shown on the theme card.
sourceUrl | string |   | Link to your source code.
cssUrl | string | ✓ | URL to the base CSS file for the theme.
preconnect | string[] |   | Origins to preconnect to on page load. See below. Optional.
vars | ThemeVar[] |   | User-configurable variables. See below.
addons | ThemeAddon[] |   | Optional extra stylesheets. See below.


<p>Addons are appended to the compiled output after the base sheet, in manifest order. They receive the same <code>{{KEY}}</code> variable substitution as the base sheet.</p>
<h2>Caching and invalidation</h2>
<p>JellyFrame caches the compiled theme CSS on disk. The cache key includes the theme version and a hash of the current var values:</p>
<pre><code>{id}__{version}__css__{varsHash}.css
</code></pre>
<ul>
<li>Changing <code>version</code> invalidates all cached files for the theme.</li>
<li>Changing a var value updates the vars hash and invalidates only the compiled files.</li>
<li>The <code>?v={hash}</code> query string on the injected <code>&lt;link&gt;</code> tag changes automatically when vars change, busting the browser cache too.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>