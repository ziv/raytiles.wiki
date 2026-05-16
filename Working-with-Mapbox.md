## Overview

Raytiles comes with **Esri** as the default maps texture providers. Esri provides free access to their maps, but the
texture quality is not the best and the major issue is that the tone is not kept between different zoom levels. This can
be a problem when you want to create a map with a consistent look and feel.

#### Example of Esri textures with different zoom levels:

<img width="500" alt="zoom levels tones" src="https://github.com/user-attachments/assets/a4198416-f424-43a7-bed4-40e66f38910e" />

The image taken from the demo app in the `sandbox` folder, the marks on the screen are part of the debugging view you
can enable if you need to.

## Providers

Raytiles is agnostic to the texture provider, you can use any provider that supports the XYZ tile format.

Personally, I prefer working with **Mapbox**, they provide better textures and the tone is kept between different zoom
levels.

To use Mapbox as the texture provider you need access token. [Create an account](https://www.mapbox.com/) and generate
an access token before continue.

## Usage

To use Mapbox as the texture provider, you can change the pool configuration to use their API. You can do this by
changing the `texture_url` property of the pool configuration to the following:

```c++
raytiles::pool_config pool_conf;

// Mapbox API URL for satellite tiles
const auto url = "https://api.mapbox.com/v4/mapbox.satellite/{zoom}/{x}/{y}.pngraw";

// Your Mapbox access token
const auto token = "...";

pool_conf.texture_url = url + "?access_token=" + token;
```

And use this pool configuration when initializing the streamer.

## Caching

If you already downloaded the Esri textures, delete them to get new textures from Mapbox. The new textures will be
downloaded and cached in the same location as the Esri textures, so you don't need to change anything else in your code.