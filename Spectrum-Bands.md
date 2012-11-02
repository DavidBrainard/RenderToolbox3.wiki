RenderToolbox3 uses sampled spectra instead of RGB colors. This improves rendering accuracy, but requires a little bookkeeping to keep track of spectral bands.

#### Renderers
Band **edges** specified at renderer build time.  The pre-built versions use 31 bands in the range 395-705nm.  This gives each band a width of 10nm.  Note that 395nm is the **bottom** of the first band, and 705nm is the **top** of the last band.

Renderer multi-spectral outputs contain multiple channels.  Mitsuba describes each channel by its edges.  pbrt-v2-spectral doesn't, so we need to keep track of this ourselves.

#### Psychtoolbox and RenderToolbox3
RenderToolbox3 likes to use band **centers**.  This allows it to work with lots of Psychtoolbox functions.

The "S" format is the most compact: [start delta n].

For Mitsuba, ReadMultispectralEXR() reads descriptions stored in the OpenEXR image, computes band centers, and reports the "S" of the multi-spectral image.

For PBRT, we have to keep track of the correct "S" that agrees with how we built pbrt-v2-spectral.  Using the defaults above, the first center would be half way along the first band, at 400nm.  So the equivalent "S" would be [400 10 31].

This is stored by default by InitializeRenderToolbox(), with getpref()/setpref().  Try:
```
InitializeRenderToolbox();
S = getpref('PBRT', 'S')
```

Say you built PBRT differently, with spectral bands in the range 368-830nm (this is the default range for Mitsuba).  Using 77 spectral bands, the width of each band would be 6nm.  The first band center would occur half way along the first band, at 368nm + 3nm = 371nm.  So the corresponding "S" would be [371 6 77].

You would need to tell RenderToolbox3 about this, using setpref():
```
InitializeRenderToolbox();
myS = [371 6 77];
```