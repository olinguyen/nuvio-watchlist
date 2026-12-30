# Nuvio TV Watchlist (Static Stremio Catalog Addon)

A static Stremio catalog addon serving a personal movie watchlist for Nuvio TV on Roku.

## Addon URL

```
https://raw.githubusercontent.com/olinguyen/nuvio-watchlist/main/manifest.json
```

## Updating the list

Edit `catalog/movie/watchlist.json` and push to `main`. Each entry needs at minimum:
- `id`: IMDb ID (e.g., `tt1832382`)
- `type`: `"movie"`
- `name`: Movie title
- `poster`: Poster image URL

Metadata and streams are resolved automatically by Cinemeta and your installed stream addons (e.g., Torrentio / Comet).
