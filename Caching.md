Raytiles includes a simple on-disk caching mechanism that stores downloaded tiles, reducing bandwidth usage and improving performance on subsequent runs. The cache is organized by type and tile coordinates, making it easy to manage or clear when needed. The cache directory and behavior are configured through the raytiles::pool_config struct.

The cache currently has no eviction policy, so it grows indefinitely as more tiles are downloaded. You can clear it manually by deleting the cache directory.

For caching purposes, the downloader pool does not cancel in-flight requests, so even if a tile is no longer needed it will still be downloaded and cached. There is https://github.com/ziv/raytiles/issues/48.

Default caching path:

```c++
std::string texture_cache_path   = "assets/texture/{}/{}/{}.png";
std::string heightmap_cache_path = "assets/heightmap/{}/{}/{}.png";
std::string normals_cache_path   = "assets/normals/{}/{}/{}.png";
```

Where the path arguments are zoom, x and z respectively.

