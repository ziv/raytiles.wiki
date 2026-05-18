Raytiles includes a simple on-disk caching mechanism that stores downloaded tiles, reducing bandwidth usage and
improving performance on subsequent runs. The cache is organized by type and tile coordinates, making it easy to manage
or clear when needed. The cache directory and behavior are configured through the raytiles::pool_config struct.

## Eviction Policy

The cache currently has no eviction policy, so it grows indefinitely as more tiles are downloaded. You can clear it
manually by deleting the cache directory.

## Known Issues

For caching purposes, the downloader pool does not cancel in-flight requests, so even if a tile is no longer needed it
will still be downloaded and cached. There is an open issue to fix it https://github.com/ziv/raytiles/issues/48.

## Configuration

Default caching path:

```c++
std::string texture_cache_path   = "assets/texture/{}/{}/{}.png";
std::string heightmap_cache_path = "assets/heightmap/{}/{}/{}.png";
std::string normals_cache_path   = "assets/normals/{}/{}/{}.png";
```

Where the path arguments are zoom, x and z respectively.

## Warming up the cache

To pre-populate the cache with tiles for a specific area, you can use the `scripts/tiles-cache.mjs`
script. The script takes a zoom 9 tile coordinates and downloads all the tiles in the area covered by that tile up to
zoom level 15. This can be useful to reduce loading times when you know you will be exploring a specific area.

Example usage:

```bash
./scripts/tiles-cache.mjs 261 380
```

By default, the script will use **Esri** for textures. Setting `MAPBOX_TOKEN` environment variable will switch to
**Mapbox**.

Note that the script will download ALL files under the level 9 tile:

- 1 tile at zoom level 9
- 4 tiles at zoom level 10
- 16 tiles at zoom level 11
- 64 tiles at zoom level 12
- 256 tiles at zoom level 13
- 1024 tiles at zoom level 14
- 4096 tiles at zoom level 15
- Total: 5461 tiles

If the script fail, it is safe to re-run it, as it will skip already downloaded tiles. You can also interrupt it at any
time and the downloaded tiles will be available in the cache for the application to use.