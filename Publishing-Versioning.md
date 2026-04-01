# Versioning

## Always bump version when changing assets

JellyFrame caches assets on disk keyed by `{id}__{version}__{type}`. If you change a CSS, JS, or server.js file without changing `version`, users will keep receiving the old cached file until they manually purge the cache.

**The rule:** every time you push a change to any asset file, bump `version` in the manifest.

```json
{ "version": "1.0.0" }  →  { "version": "1.1.0" }
```

## What triggers cache invalidation

| Change | Cache busted |
|---|---|
| `version` string changed | All cached files for the mod/theme |
| Var value changed by user | Hash-keyed compiled files only |
| Manual purge via Settings tab | Whatever the user selects |
| No change | Nothing — cached files are served as-is |

## Recommended versioning scheme

Use [SemVer](https://semver.org/):

- `MAJOR.MINOR.PATCH`
- Bump `PATCH` for bug fixes and small tweaks
- Bump `MINOR` for new vars, new addons, new features
- Bump `MAJOR` for breaking changes (renamed vars, removed features)

## What NOT to do

**Do not use `"version": "latest"`**. JellyFrame uses the version string as a cache key. If the version never changes, the cache never invalidates, and users never see your updates.

**Do not change asset URLs without bumping version**. Moving a file to a new URL at the same version string means JellyFrame still serves the old cached content.

## Rolling releases with jsDelivr

Use git tags and reference them in your asset URLs:

```json
{
  "version": "1.2.0",
  "cssUrl": "https://cdn.jsdelivr.net/gh/you/repo@1.2.0/theme.css"
}
```

When you release:

1. Make your changes
2. Commit and push
3. `git tag 1.2.0 && git push origin 1.2.0`
4. Update `mods.json` / `themes.json` — bump `version` to `"1.2.0"`, update all jsDelivr URLs to `@1.2.0`
5. Push the updated manifest

Users who have auto-loaded your manifest will see the version change on next Save and their cache will be invalidated automatically.
