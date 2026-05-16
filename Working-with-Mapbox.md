## Overview

Raytiles ships with **Esri** as the default satellite-imagery provider. Esri offers free access to their tiles, but the texture quality is mediocre and — more importantly — the color tone is not consistent across zoom levels. This becomes a problem when you want a map with a uniform look and feel, since neighboring tiles at different LODs can visibly mismatch.

#### Example of Esri textures across different zoom levels

<img width="500" alt="zoom levels tones" src="https://github.com/user-attachments/assets/a4198416-f424-43a7-bed4-40e66f38910e" />

The screenshot is taken from the demo app in the `sandbox` folder. The marks on the screen are part of the debug view, which you can enable when needed.

## Providers

Raytiles is agnostic to the texture provider: any service that follows the XYZ (slippy-map) tile convention will work.

Personally, I prefer working with **Mapbox** — the textures are higher quality and the tone is kept consistent across zoom levels.

To use Mapbox as the texture provider you'll need an access token. [Create an account](https://www.mapbox.com/) and generate an access token before continuing.

## Usage

To use Mapbox as the texture provider, set the `texture_url` field of `pool_config` to the Mapbox satellite endpoint, with your access token appended as a query parameter:

```c++
Raytiles::pool_config pool_conf;

// Mapbox API URL for satellite tiles
const std::string url = "https://api.mapbox.com/v4/mapbox.satellite/:zoom:/:x:/:z:.pngraw";

// Your Mapbox access token
const std::string token = "...";

pool_conf.texture_url = url + "?access_token=" + token;
```

Then pass this `pool_conf` when initializing the streamer.

## Caching

If you have already downloaded Esri tiles, delete them so the new textures will be fetched from Mapbox. Mapbox tiles are cached in the same location as the Esri ones, so no other code changes are required.
