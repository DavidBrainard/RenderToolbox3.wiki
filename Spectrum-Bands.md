RenderToolbox3 uses sampled spectra instead of RGB colors. This improves rendering accuracy, but requires a little bookkeeping to keep track of spectrum bands.  This page describes the spectrum bands in multi-spectral images, as seen by renderers and RenderToolbox3.

#### Renderers
The renderers PBRT and Mitsuba must be [built from source](Building Renderers) in order to use sampled spectra.  The pre-built renderers on the RenderToolbox3 [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads) page are configured to sample the spectrum with 31 bands, in the range 395-705nm.

Note that spectrum values specified at renderer build time refer to spectrum band **edges**.  So 395nm is the **low** edge of the first band, and 705nm is the **high** edge the last band.  This gives each band a width of 10nm.

Each renderer outputs images with multiple color channels, one for each spectrum band.  Mitsuba saves a description of the spectrum band for each color channel, so RenderToolbox3 is able to read band descriptions along with image data.  pbrt-v2-spectral doesn't save band descriptions, so RenderToolbox3 keeps track of PBRT spectrum bands using a different mechanism (see below).

#### RenderToolbox3 and Psychtoolbox
Unlike renderers, RenderToolbox3 describes spectrum band in terms of band **centers**.  This allows RenderToolbox3 to use lots of colorimetric tools from [Psychtoolbox](http://docs.psychtoolbox.org/PsychColorimetric).

Specifically, RenderToolbox3 uses the Psychtoolbox ["S"](http://docs.psychtoolbox.org/WlsToS) format, which is a compact descriptions the spectrum bands in an image.  It is matrix with 3 elements:
```
S = [start delta n]
```
where `start` is the center of the lowest band, `delta` is the width of each band, and `n` is the total number of spectrum bands.   `start` and `delta` are wavelengths in nanometers.

The "S" representation of the RenderToolbox3 pre-built renderers would be:
```
S = [400 10 31]
```
with the `start` value falling half way along the first spectrum band, at 395nm + 10nm/2 = 400nm.

#### Determining "S"
For Mitsuba, RenderToolbox3 determines the "S" of a multi-sprectral image by reading band descriptions saved in the image file.  The `ReadMultispectralEXR()` function returns an "S" along with multi-spectral image data.

For PBRT, RenderToolbox3 always uses the same "S".  The `InitializeRenderToolbox()` function stores a default "S", which can later by accessed with Matlab's built-in getpref() and setpref() functions.  Try:
```
InitializeRenderToolbox();
S = getpref('PBRT', 'S')
```

#### Using a Different "S"
You might want to build renderers to use different spectrum bands.  For example, the official releases of Mitsuba samples the spectrum in the range 368-830nm.  If you were to build PBRT to use the same range, you would need to tell RenderToolbox3 about your new "S".

The range 368-830nm spans 462mn.  If you sample this with 77 spectrum bands, the width of each band would be 6nm (a nice even number).  The first band **center** would occur half way along the first band, at 368nm + 3nm = 371nm.  So the "S" description for this sampling would be:
```
S = [371 6 77]
```

You would need to tell RenderToolbox3 about this "S", using setpref():
```
InitializeRenderToolbox();
S = [371 6 77];
setpref('PBRT', 'S', S);
```
