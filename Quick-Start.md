Quick start with minimal configuration.

## Anchor Point

The anchor point is the tile that will be used as the reference point for positioning the tiles in the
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

See [anchors](./Anchors) for a table of recommended `base_zoom_tile_size` values for different latitudes.

## Configuration

Now we have all the minimal information we need to configure the raytiles, all the required steps are described in the
following code in the comments:

```c++
/// Quick Start example for raytiles
/// @see https://github.com/ziv/raytiles/tree/main/sandbox/quick_start.cpp
///
#include "raylib.h"
#include "raytiles/raytiles.h"

int main() {
    InitWindow(800, 600, "Raytiles Quick Start");

    // 1.
    // seems like a lot of configuration,
    // but we will use the default values for most of them
    raytiles::world_config w;
    raytiles::streaming_config s;
    raytiles::rendering_config r;
    raytiles::pool_config p;

    // 2.
    // the only change we made is the anchor
    // point and the tile size we calculated
    // in the previous steps
    w.anchor_x_tile = 248;
    w.anchor_z_tile = 160;
    w.base_zoom_tile_size = 43769;

    // 3.
    // initialize the raytiles streamer
    raytiles::streamer streamer(w, s, r, p);

    // 4.
    // app camera
    Camera3D camera = {0};
    camera.up = (Vector3){0.0f, 1.0, 0.0f};
    camera.fovy = 60.0f;
    camera.projection = CAMERA_PERSPECTIVE;

    // 5.
    // camera located at the origin, 5000m above
    // the ground, looking to the south-east
    camera.position = (Vector3){0.0f, 5000.0f, 0.0f};
    camera.target = (Vector3){-1000.0f, 4700.0f, -1000.0f};

    // 6.
    // You have to call "rlSetClipPlanes" to render to the horizon
    rlSetClipPlanes(streaming.near_plane, streaming.far_plane);

    // loading loop example
    for (;;) {
        streamer.update(camera, world_offset);
        if (!streamer.is_loading()) break;

        const auto loading = streamer.get_loading();
        BeginDrawing();
        ClearBackground(BLACK);
        DrawText(TextFormat("Loading... %.1f%%", loading * 100.0f), 350, 350, 50, WHITE);
        EndDrawing();
    }
    
    while (!WindowShouldClose()) {
        // 7.
        // do your staff here, for example, update
        // the camera position based on user input
        streamer.update(camera);

        BeginDrawing();
        ClearBackground(RAYWHITE);
        BeginMode3D(camera);
        // 8.
        // render the tiles around
        // the camera in 3D mode
        streamer.draw(camera);
        EndMode3D();
        EndDrawing();
    }

    CloseWindow();
    return 0;
}

```

## Results

After a few seconds of loading (consider your internet connection and the tile provider you are using), you should see
the following result:

![Quick Start Example](res/quick-start.png)

For more realistic results, you'll have to configure the sky, lighting and shadows, which is covered in the [configuration](./Configuration) page.
