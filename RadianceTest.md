The RadianceTest scene tests renderer outputs for consistency with physical radiance units.  It varies things like light intensity, distance between light and target, and distance between target and camera, and checks for expected changes in output magnitude.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTest%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTest%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a point light with unit intensity at all wavelengths, shining on the surface of a square reflector.  The vector connecting the point light to the center of the reflector is normal to the reflector's surface.  The reflector has a matte material with perfect reflectance at all wavelengths.  A camera views the reflector from "above" and at an angle.  The vector connecting the center of the camera to the center of the reflector makes a 45 degree angle with the reflector's surface normal.

The scene has 8 conditions that affect how much light should reach the reflector and the camera:
 * The "reference" condition establishes a baseline for comparison, with several parameters set to "usual" values:
   * The point light is 100 meters (or arbitrary distance units) from the reflector.
   * The vector connecting the point light to the center of the reflector is normal to the reflector's surface.
   * The camera is 7.1 meters from the reflector.
   * The vector connecting the center of the camera to the center of the reflector makes a 45 degree angle with the reflector's surface normal.
   * The light uses a uniform "white" spectrum with unit intensity at all wavelengths, sampled every 5nm between 300nm and 800nm.
 * The "2xFarLight" condition doubles the distance from the point light to the reflector.  As a consequence, the light that reaches the reflector is 1/4 as intense, and the reflection towards the camera has 1/4 of its usual radiance.
 * The "2xFarCamera" condition restores the point light to its usual distance, but moves the camera to twice its normal distance from the reflector.  The result is that the light reaching the camera has its usual radiance, but covers 1/4 of its usual area.
 * The "rotateReflector" condition restores the camera to its usual distance, but rotates the reflector about it's center by 41.4 degrees, so that vector connecting the point light to the center of the reflector forms a 41.4 degree angle with the reflector's surface normal.  The result is that the reflector catches less illumination from the point light, and the reflection towards the camera has about 3/4 of its usual radiance.  Note that `cos(41.4)` approximately equals 3/4, so this result is consistent with a cosine radiance falloff.
 * The "rotateCamera" condition restores the reflector to its usual orientation, but rotates the camera in a circular orbit about the reflector, so that the vector connecting the center of the camera to the center of the reflector makes a 10 degree angle with the reflector's surface normal.  The distance from the camera to the reflector is unchanged.  The reflector appears larger because the camera views it nearly straight-on, but the reflection towards the camera has the usual radiance.
 * The "sparseSpectrum" condition restores all objects to their usual locations, but replaces the light spectrum with a "sparse" spectrum sampled every 10nm instead of every 5mn.  The light reflected towards the camera has its usual radiance, over its usual area.  This result suggests that the renderers interpret illuminant spectra in units of power-per-nanometer, as opposed to power-per-spectrum-band.
 * The "unitAreaLight" condition restores the illuminant spectrum to the usual 5mn sampling, but replaces the point light with a flat, circular, diffuse area light with unit area.  The vector connecting the center of the area light with the center of the reflector is normal to both the area light and the reflector.  The total power emitted towards the reflector is approximately the same as in the "reference" condition.  The light reflected towards the camera has its usual radiance, over its usual area.
 * The "halfAreaLight" condition reduces the surface area of the area light by half.  The light reflected towards the camera has 1/2 of its usual radiance, over its usual area.

For PBRT and Mitsuba, the results of all conditions are consistent with physical expectations for point lights, area lights, diffuse reflectors, and pinhole cameras.

#### Rendering
The script `MakeRadianceTest.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/RadianceTest/MakeRadianceTest.m
```

#### Figure
The script `MakeRadianceTestFigure.m` produces a summary of results from the  RadianceTest conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTestFigure.png]]

Renderings and data from each condition are shown in separate rows.  The column on the left shows renderings from PBRT.  The middle column shows renderings from Mitsuba.  By visual inspection, the renderers produce similar renderings.

The column on the right shows power reflected towards the camera, at one wavelength, across the width of each rendering, at the location of the dashed orange or blue line.  The power has a central plateau in all conditions.  The width and height of the plateau are consistent with the physical expectations for each condition: remaining constant or shrinking by a predictable factor compared to the "reference" condition, as described above.

#### Radiometric Units
We would like to know the specific radiometric units used by the renderers PBRT and Mitsuba, including teh units they expect for input spectra and the units they write to output files.  Determining these units relies on some of the things we learned from this [[RadianceTest]] and also the [[ScalingTest]].
 
A key fact we learned in this [[RadianceTest]] is that the output of both PBRT and Mitsuba behaves (as it should) like illuminance (units of Power per Unit Area) in the sensor plane, for an rather simple camera model, as long as pixel size and properties of the samplers/integrators are held fixed.  (See [[ScalingTest]] for information on how those factors affect the output; these are renderer dependent.)  We'll use the term "fixed camera properties" below to refer to the case where we hold all the camera, pixel size, and sampler/integrator properties fixed, as what we want to do here is figure out the radiometric units that go with such "fixed camera properties".
 
For fixed camera properties, there is a one-to-one mapping between sensor illuminance and the radiance (Power Per Area Per Sr) of surfaces in the scene.  This means that for fixed camera properties, the radiance of surfaces in the scene is related to the image produced by the renderer by a single multiplicative scale factor. We'll call this factor the **rendererRadiometricUnitFactor**, and what we want to do here is figure out what that factor is.
 
The renderers are happy to spline input spectra to the wavelength sampling that they have been compiled to use, so the natural convention with respect to wavelength sampling is to treat light power as being in units of Power Per Wavelength Unit.  Typically we think in nm, but the renderers really don't care.  Note that this convention differs from the Psychtoolbox, which uses the convention that light power is in units of Power Per Wavelength Band. This difference will matter to us (a lot) when we convert images produced by RTB into (e.g.) XYZ or LMS images, as we will have to handle this convention switch properly in the code that integrates the output hyperspectral images against sensor sensitivities.  Basically, in the code that converts to XYZ or other sensor coordinates, we should multiply the answer we get by the delta wavelength sampling that the renderer is using.  We would typically omit that factor in a Psychtoolbox summation over wavelength when computing sensor responses.
 
In this [[RadianceTest]], we render a reference condition we render a perfect Lambertion diffuser with unit reflectance at all wavelengths under a point source with unit power at the same set of wavelengths.  The point source is 100 distance units from the diffuser, and the camera 7.1 distance units from the surface.  The camera distance doesn't matter, however.
