When using tiles in different zoom levels, you may encounter gaps between them due to differences in resolution and
alignment.

To handle these gaps, you can use one of the following approaches, or a combination of both (depending on your specific
needs and the visual quality you want to achieve and the quality of the area you are rendering, e.g. mountains vs. flat
areas):

## Tile Skirts

Tile skirts are additional geometry that extends the tile margins downward, creating a "skirt" that helps to cover gaps
between adjacent tiles.

The default value is `0` which means no skirts:

```c++
raytiles::rendering_config config;

config.skirt_drop = 0.0f;
```

You can specify a fixed skirt drop for all zoom levels:

```c++
config.skirt_drop = 1000.0f; // Drop 1000 units below the tile
```

## Skirt Overlap

The configuration allow you to specify an overlap between tiles for each zoom level. This can help
to ensure that adjacent tiles blend together more seamlessly, reducing the appearance of gaps.

The default values is without overlap:

```cpp
std::unordered_map<Zoom, float> skirt_overlap = {
    {9,  1.0f},
    {10, 1.0f},
    {11, 1.0f},
    {12, 1.0f},
    {13, 1.0f},
    {14, 1.0f},
    {15, 1.0f},
};
```

You can use same proportion overlaps for all zoom levels:

```cpp
std::unordered_map<Zoom, float> skirt_overlap = {
    {9,  1.01f},
    {10, 1.01f},
    {11, 1.01f},
    {12, 1.01f},
    {13, 1.01f},
    {14, 1.01f},
    {15, 1.01f},
};
```

Or different overlaps for different zoom levels:

```cpp
std::unordered_map<Zoom, float> skirt_overlap = {
    {9,  1.02f},
    {10, 1.01f},
    {11, 1.0f},
    {12, 1.0f},
    {13, 1.0f},
    {14, 1.0f},
    {15, 1.0f},
};
```