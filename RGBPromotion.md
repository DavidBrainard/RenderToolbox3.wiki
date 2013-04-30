The RGBPromotion scene exposes the algorithms that renderers use to "promote" RGB reflectances to internal spectral representations, and checks the promoted spectra for sanity.

#### Description
The RGBPromotion example scene is based on the `PromoteRGBReflectance()` utility, which renders a matte reflector with a given RGB reflectance, under an arbitrary illuminant.  The `PromoteRGBReflectance()` utility is located here:
```
(path-to-RenderToolbox3)/Utilities/SpectralPromotion/PromoteRGBReflectance.m
```

`PromoteRGBReflectance()` is based on a simple scene.  A camera views a square matte reflector, such that the camera's viewing axis coincides with the normal vector at the center of the reflector.  The reflector uses an arbitrary RGB reflectance provided by the user.  The scene is illuminated with a "sun" light aligned so that all of the illuminating rays are parallel with the camera's viewing axis.  The "sun" uses an arbitrary spectrum provided by the user.

`PromoteRGBReflectance()` allows a renderer to render the simple scene, and obtains a multispectral output image.  It reads the output spectrum from a pixel that corresponds to the center of the matte reflector.  This output spectrum depends on several quantities including:
 * the RGB reflectance that the user provided
 * the illuminant spectrum that the user provided
 * the algorithm that the renderer used to "promote" the RGB reflectance to its internal spectral representation

`PromoteRGBReflectance()` estimates the "promoted" reflectance spectrum that the renderer used internally by taking the output pixel spectrum, dividing out the illuminant spectrum, and dividing out a scene-specific constant that is related to the scene geometry.  It returns this "promoted" spectrum.  It also returns a new RGB reflectance, based on the "promoted" spectrum, for direct comparison with the original RGB reflectance that the user provided.  The RGB down-conversion is based on CIE XYZ 1931 color matching functions.

The RGB Promotion example invokes `PromoteRGBReflectance()` several times, with different RGB reflectances and illuminant spectra.  It plots the original RGB reflectances for visual comparison with the "promoted" spectra, and with the down-converted RGB reflectances based on CIE XYZ 1931.  It superimposes results from PBRT and Mitsuba.

Generally, by visual comparison:
 * the "promoted" spectra from PBRT and Mitsuba are quite similar
 * the "promoted" spectra depend on the illuminant weakly or not at all
 * the "promoted" spectra seem to scale linearly with initial RGB values, so the renderers probably are not performing any gamma correction.
 * the sum of "red", "green" and "blue" promoted spectra is approximately equal to the a "white" promoted spectrum, so the renderers seem to be promoting RGB values to spectral representations in a linear fashion.
 * the down-converted RGB reflectances based on CIE XYZ 1931 are not the same as the original RGB reflectances

Perhaps the down-converted RGB reflectances differ from the original RGB reflectances because the renderers do not "promote" spectra using CIE XYZ 1931 matching functions.  Regardless, `PromoteRGBReflectance()` makes it easy to expose the promotion that the renderers perform.

#### Figure
The script `MakeRGBPromotionFigure.m` produces a summary of RGB promotion results.  It is located here:
```
(path-to-RenderToolbox3)/ExampleScenes/RGBPromotion/MakeRGBPromotionFigure.m
```

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RGBPromotion/RGBPromotionFigure.png]]

There are 8 plots, organized into 4 pairs. 

Plots in the left half of the figure show results for an original RGB reflectance that is red-looking (titled "RGB=[0.8 0.1 0.4]", with red point markers).  Plots in the right half show results for an original RGB reflectance that is gray-looking (titled "RGB=[0.5 0.5 0.5]", with gray point markers).

Plots in the top row show results obtained using the a CIE daylight illuminant spectrum correlated to 4000K (labeled "CIE-day-4000").  Plots in the bottom row show results obtained using the a CIE daylight illuminant spectrum correlated to 10000K (labeled "CIE-day-10000").

Plots come in pairs.  Within each pair, the left plot shows RGB reflectances, with "R" (red), "G" (green), and "B" (blue) components separated.  Components for original RGB reflectances use "X" and "O" markers for Mitsuba and PBRT, respectively.  Since the original RGB reflectances are the same for both renderers, the "X" markers always fill in the "O" markers.

Components for down-converted RGB reflectances based on CIE XYZ 1931 matching functions use "+" and "[]" markers for Mitsuba and PBRT, respectively.  These components differ from the original RGB components.  Nevertheless, Mitsuba and PBRT generally agree, so the "+" markers generally fill in the "[]" markers.

Within each pair of plots, the right plot shows "promoted" spectra, which are defined for wavelengths in the range 400-700nm. Components for "promoted" spectra use "X" and "O" markers for Mitsuba and PBRT, respectively.  Mitsuba and PBRT generally agree, so the "X" markers generally fill in the "O" markers.  The promoted spectra generally have the same shape as the original RGB reflectances.

For visual comparison:
 * all RGB and spectrum values are normalized by maximum value
 * spectrum wavelengths are plotted in reverse order, the same order as RGB components