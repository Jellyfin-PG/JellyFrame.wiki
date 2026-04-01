# Hosting Your Manifest and Assets

All JellyFrame assets must be publicly accessible over HTTPS with CORS headers allowing any origin.

## Manifest files (`mods.json` / `themes.json`)

The manifest is fetched by the JellyFrame plugin running on your Jellyfin server. It must:

- Be served over HTTPS
- Return valid JSON (an array of entries)
- Include the header `Access-Control-Allow-Origin: *`
- Return quickly — the user waits for this response when they click Load

Set `Cache-Control: no-cache` on the manifest so users always get your latest entries.

## Asset files (CSS, JS, server.js)

Asset files are fetched and cached server-side. They must:

- Be served over HTTPS
- Include `Access-Control-Allow-Origin: *`
- Be stable at the same URL for a given version

Assets can have long cache headers on the HTTP level since JellyFrame manages its own disk cache keyed by version string.

## Recommended: GitHub + jsDelivr

**GitHub raw** is best for manifests — it's always fresh:
```
https://raw.githubusercontent.com/{user}/{repo}/{branch}/mods.json
```

**jsDelivr** is best for assets — it's a global CDN with automatic CORS:
```
https://cdn.jsdelivr.net/gh/{user}/{repo}@{tag}/{path}/style.css
```

Use a git tag for each release. Point your manifest `version` field and your jsDelivr URL at the same tag:

```json
{
  "id": "my-mod",
  "version": "1.2.0",
  "cssUrl": "https://cdn.jsdelivr.net/gh/yourname/my-mod@1.2.0/style.css"
}
```

When you release `1.3.0`, create a new git tag, update the manifest `version` to `"1.3.0"`, and update the jsDelivr URLs. JellyFrame detects the version change and re-downloads all assets.

## Cloudflare Pages / Netlify

Good choice if you want a custom domain or more control. Deploy your static files and enable CORS via a `_headers` file (Netlify) or a `_headers` file / Worker (Cloudflare Pages):

```
# Netlify _headers
/*
  Access-Control-Allow-Origin: *
```

## Self-hosting

Any static file server with HTTPS and CORS works. Nginx example:

```nginx
location /jellyframe/ {
    root /var/www;
    add_header Access-Control-Allow-Origin *;
    add_header Cache-Control "public, max-age=86400";
}
```
