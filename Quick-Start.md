Quick start with minimal configuration.

## Anchor Point

The anchor point is the point on the tile that will be used as the reference point for positioning the tile in the
world. Its location is raylib's world coordinates (0,0,0).

Open [what the tile](https://labs.mapbox.com/what-the-tile/) tool and choose a tile that you want to use as the anchor
point at zoom level 9.

Example:

<img src="./res/tile-choosing.png" alt="anchor point selection" width="400">

We will need the X and Y coordinates of the tile, which are 248 and 160 respectively in this example.

## Tile Size

We are calculating the tile size to avoid distortions around the rendered area. This allows us to use the same tile size
for all the tiles (fixed size tiles), and avoid having to calculate the size of each tile based on its latitude.

The tile size is dependent on the zoom level and the latitude of the tile:

$$\text{Tile Width (meters)} = \frac{C \cdot \cos(\phi)}{2^z}$$

Where:

- C is the circumference of the Earth (approximately 40,075 km)
- φ is the latitude of the tile
- z is the zoom level

In our example, the zoom in 9 and the latitude is ~56 degrees, we can use the those values to calculate the tile width:

$$\text{Tile Width} = \frac{40075016 \cdot \cos(56^\circ)}{512}$$

$$\text{Tile Width} = \frac{40075016 \cdot 0.55919}{512} \approx 43,769 \text{ meters}$$

## Configuration

Now we have all the minimal information we need to configure the raytiles:

```c++
#include "raytiles/raytiles.h"


```
