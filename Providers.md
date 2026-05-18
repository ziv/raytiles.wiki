**Raytiles** is designed to be provider-agnostic, allowing you to use any tile server that follows the XYZ tiling scheme (slippy-map format).

It ships with built-in provider, **Esri** for textures and **Mapzen** for heightmaps (Terrarium format) and normals, but you can plug in any other provider via the `raytiles::pool_config` struct.

### Heightmap and Normals Provider

It is not recommended to replace the elevation provider, since the height-calculation strategy is tightly coupled to the
encoding of the heightmap. The texture provider, on the other hand, can be replaced freely.

Mapzen's height-encoding reference [can be found here](https://github.com/tilezen/joerd/blob/master/docs/formats.md).

### Texture Provider

The default texture provider is configured as follows:

```c++
raytiles::pool_config pool_conf;

pool_conf.texture_url = "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/:zoom:/:y:/:x:";
```

Checkout the [working with Mapbox](./Working-with-Mapbox) for full working example.


