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
 * The "unitAreaLight" condition restores the illuminant spectrum to the usual 5mn sampling, but replaces the point light with a diffuse area light.  The area light is a flat circle with unit area.  The vector connecting the center of the area light with the center of the reflector is normal to both the area light and the reflector.  The total power emitted towards the reflector is approximately the same as in the "reference" condition.  The light reflected towards the camera has its usual radiance, over its usual area.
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