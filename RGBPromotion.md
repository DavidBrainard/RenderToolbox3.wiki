The RGBPromotion scene exposes the algorithms that renderers use to "promote" RGB reflectances to internal spectral representations, and checks the promoted spectra for sanity.

#### Description
The RGBPromotion example scene is based on the `PromoteRGBReflectance()` utility, which renders a matte reflector with a given RGB reflectance, under an arbitrary illuminant.  The `PromoteRGBReflectance()` utility us located here:
```
(path-to-RenderToolbox3)/Utilities/SpectralPromotion/PromoteRGBReflectance.m
```

`PromoteRGBReflectance()` is based on a simple scene.  A camera views a square matte reflector, such that the camera's viewing axis coincides with the normal vector at the center of the reflector.  The reflector uses an arbitrary RGB reflectance provided by the user.  The scene is illuminated with a "sun" light aligned so that all of the illuminating rays are parallel with the camera's viewing axis.  The "sun" uses an arbitrary spectrum provided by the user.

`PromoteRGBReflectance()` allows a renderer to render the simple scene, and obtains a multispectral output image.  It reads the output spectrum from a pixel that corresponds to the center of the matte reflector.  This output spectrum depends on several quantities including:
 * the RGB reflectance that the user provided
 * the illuminant spectrum that the user provided
 * the algorithm that the renderer used to "promote" the RGB reflectance to its internal spectral representation

`PromoteRGBReflectance()` "divides out" the illuminant spectrum from the obtained output spectrum, to obtain a spectrum that is similar to the "promoted" reflectance that the renderer used internally.  It returns this "promoted" spectrum, normalized by its maximum value.  It also returns a new RGB reflectance, based on the "promoted" spectrum, for direct comparison with the original RGB reflectance that the user provided.  The RGB down-conversion is based on CIE XYZ 1931 color matching functions.

The RGB Promotion example invokes `PromoteRGBReflectance()` several times, with different RGB reflectances and illuminant spectra.  It plots the original RGB reflectances for visual comparison with the "promoted" spectra, and with the down-converted RGB reflectances based on CIE XYZ 1931.  It superimposes results from PBRT and Mitsuba.

Generally, by visual comparison:
 * the "promoted" spectra from PBRT and Mitsuba are quite similar
 * the "promoted" spectra do not depend on the illuminant
 * the down-converted RGB reflectances are not the same as the original RGB reflectances

Perhaps the down-converted RGB reflectances differ from the original RGB reflectances because the renderers do not "promote" spectra using CIE XYZ 1931 matching functions.  Regardless, `PromoteRGBReflectance()` makes it easy to expose the promotion results that the renderers do use. 

#### Figure
The script `MakeRGBPromotionFigure.m` produces a summary of RGB promotion results.  It is located here:
```
(path-to-RenderToolbox3)/ExampleScenes/RGBPromotion/MakeRGBPromotionFigure.m
```

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RGBPromotion/RGBPromotionFigure.png]]

Figures in the top row show results obtained using the a CIE daylight spectrum correlated to 4000K (labeled "CIE-day-4000").  Figures in the bottom row show results obtained using the a CIE daylight spectrum correlated to 10000K (labeled "CIE-day-10000").

Figures on the left show results for an original RGB reflectance that is red-looking (titled "RGB=[0.8 0.1 0.4]", with red point markers).  Figures on the right show results for an original RGB reflectance that is gray-looking (titled "RGB=[0.5 0.5 0.5]", with gray point markers).

