**Raytiles** uses an anchor-based system to decide which part of the world to stream and render. An anchor is a point
in the world that serves as the reference for streaming and rendering. This point becomes your raylib world origin
(`X=0, Y=0, Z=0`).

### Anchor Configuration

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

### Tile Size Configuration

When settings an anchor it is important set the `base_zoom_tile_size`. This is the size of the tile at the minimum zoom
level (9) and its default value is `66400.0f` (this size fit latitudes around 35 degrees).

To calculate the `base_zoom_tile_size` for your area of interest, you can use the following formula:

$$\text{Tile Width (meters)} = \frac{C \cdot \cos(\phi)}{2^z}$$

Where:

- C is the circumference of the Earth (approximately 40,075 km)
- φ is the latitude of the tile
- z is the zoom level

For your convenience, here a table of recommended `base_zoom_tile_size` values for different latitudes:

| Latitude | Base Zoom Tile Size (meters) | Example Location          |
|----------|------------------------------|---------------------------|
| 0°       | 78,000                       | Quito / Equator           |
| 10°      | 77,000                       | Caracas                   |
| 20°      | 74,000                       | Mexico City / Honolulu    |
| 30°      | 68,000                       | Cairo / Houston           |
| 40°      | 60,000                       | Madrid / New York         |
| 50°      | 50,000                       | London / Prague           |
| 60°      | 39,000                       | Oslo / Saint Petersburg   |
| 70°      | 27,000                       | Tromsø / Murmansk         |
| 80°      | 14,000                       | Qaanaaq (Arctic)          |

Checkout the [quick start](./Quick-Start) for full working example.