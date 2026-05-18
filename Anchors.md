
**Raytiles** uses an anchor-based system to decide which part of the world to stream and render. An anchor is a point
in the world that serves as the reference for streaming and rendering. This point becomes your raylib world origin
(`X=0, Y=0, Z=0`).

To define an anchor, find the tile coordinates (x, y, zoom) for the location you want to stream.

You can use the following tools to find the tile coordinates for a specific location:

- https://labs.mapbox.com/what-the-tile/
- https://tools.geofabrik.de/calc/#type=geofabrik_standard&grid=1

Find the tile at zoom 9 closest to your area of interest and put those values in the configuration:

```c++
raytiles::world_config world;

world.anchor_x_tile = 123;
world.anchor_z_tile = 456;
```

Checkout the [quick start](./Quick-Start) for full working example.