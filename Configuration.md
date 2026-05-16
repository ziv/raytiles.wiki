## World Configuration

World topology / geometry parameters. Everything in this struct is
effectively immutable once a `streamer` exists: changing any field
requires rebuilding meshes, re-uploading textures, or re-anchoring the
world. Set once at construction.

### Anchor Point

World-space anchor in tile coordinates at `base_zoom`. The streamer
translates tile XY to world XZ relative to this anchor so the world
origin is wherever you want it (e.g. your runway).

We are using raylib's coordinates system where XZ plane is the world surface.

```c++
int anchor_x_tile = 306;
int anchor_z_tile = 207;
```    

The following services can help choose your anchor. Select an area at the right zoom level (9 is the default) and use
the values in the configuration as described above.

- https://labs.mapbox.com/what-the-tile/
- https://tools.geofabrik.de/calc/

The format `(X,Y,Z)` you'll see in those services is translated to:

$zoom = Z, x=X, z=Y$

```c++
// default zoom is 9 (Z)
int anchor_x_tile = X;
int anchor_z_tile = Y;
```   

/// Lowest level-of-detail zoom that will ever be loaded. Tiles outside the
/// camera's near radius are kept at this zoom to bound the working set.
/// Changing this value also requires updating `streaming_config::thresholds`
/// and `base_zoom_tile_size`. Note: this library has never been tested
/// with a `base_zoom` lower than 9.
int base_zoom = 9;

/// Highest level-of-detail zoom available. Tiles directly under the camera
/// are subdivided up to this zoom.
/// Changing this value also requires updating `streaming_config::thresholds`.
/// 15 is the maximum zoom currently supported.
int max_zoom = 15;

/// World size (in meters) of one tile at `base_zoom`. Tiles at higher zooms
/// are scaled by `1 / (1 << (zoom - base_zoom))`.
float base_zoom_tile_size = 66400.0f;

/// Skirt geometry overlap factor (per side) used to hide cracks between
/// neighboring tiles at different LODs. Expressed relative to a tile at
/// `max_zoom`. Baked into generated meshes.
float skirt_size = 0.01f;

/// Vertical drop (in meters) of the skirt geometry below each tile's edge.
/// Larger values hide cracks more reliably but cost more fill rate. Baked
/// into generated meshes.
Meters skirt_drop = 1000.0f;

/// Generate trilinear / anisotropic mipmaps for the albedo texture on
/// upload. Strongly recommended; avoids shimmering at distance.
bool use_mipmap = true;

/// Whether to emit log lines from the streamer. Logs from the main
/// thread/process are routed through raylib's `TraceLog`.
bool use_logger = false;

## Streaming Configuration

## Rendering Configuration

## Pool Configuration
