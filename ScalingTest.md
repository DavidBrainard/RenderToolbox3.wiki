The ScalingTest scene tests which rendering parameters affect the absolute magnitude of renderer outputs.  It varies things like camera lens radius and exposure time, and the number of light samples and image pixels used to create output images.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/ScalingTest/ScalingTest%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/ScalingTest/ScalingTest%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a sphere with mate green reflectance, illuminated by a point light with uniform intensity across the spectrum.  The camera views the sphere from "below" the point light, so that the light, camera and sphere are not collinear.

The scene has 6 conditions that affect the absolute values of pixel spectrum components that the renderers write into output image files:
 * The "reference" condition establishes a baseline for comparison. The camera uses its "usual" lens radius and exposure duration, output images are of "usual" dimensions, and images are reconstructed with Gaussian filters of "usual" width.
 * The "2xExposure" condition doubles the camera "exposure" time that the renderers should model during rendering.  This might be expected to increase the absolute magnitude of output image pixels, but in fact it had no effect on pixel magnitudes.  Note that it was unclear how to correctly set the exposure time in PBRT, and some plausible combinations of parameters caused PBRT errors.
 * The "2xLens" condition restores camera exposure time to its usual value, and doubles the radius of the camera lens that renderers should model.  This might be expected to increase the camera's light gathering power and increase the absolute magnitude of of output image pixels, but in fact it had no effect on pixel magnitudes.
 * The "2xSamples" condition restores the camera to usual, and doubles the number of light samples used during renderer integration.  For PBRT, this had the effect of doubling the magnitude of output pixels in the region of the sphere.  For Mitsuba, this had no effect.
 * The "2xFilter" condition restores the number of integration samples to usual, and doubles the width of the Gaussian image reconstruction filter that renderers use when computing output image pixel magnitudes. For PBRT this had the effect of quadrupling the magnitude of output pixels in the region of the sphere.  For Mitsuba, this had no effect.
 * The "2xPixels" condition restores the reconstruction filter to usual and doubles the pixel dimensions of the output image.  This might be expected to divide light samples across more pixels and reduce the absolute magnitude of individual pixels, but in fact it had no effect on pixel magnitudes.

It seems that both renderers normalize their outputs for changes in camera exposure duration, lens radius, and output image dimensions (or that they simply don't model any effect of these quantities on output magnitude).

For PBRT, 2 conditions had an effect.  Increasing the number of light samples used during integration increased the value of some output pixels by the same factor.  One possible explanation for this is that the number of light samples is similar to the effective "amount of light" in the scene.  Also, increasing the width of PBRT's image reconstruction filter increased the value of some output pixels by the same factor, squared.  One possible explanation is that the width of the 2-dimensional reconstruction filter is related to the "light gathering ability" of each image pixel.

For Mitsuba, none of the conditions affected the absolute magnitude of output image pixels, so it seems that Mitsuba normalizes its output for changes in number of light samples and width of image reconstruction filter, where PBRT does not.

#### Rendering
The script `MakeScalingTest.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/ScalingTest/MakeScalingTest.m
```

#### Figure
The script `MakeScalingTestFigure.m` produces a summary of results from the  ScalingTest conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/ScalingTest/ScalingTestFigure.png]]

Renderings and data from each condition are shown in separate rows.