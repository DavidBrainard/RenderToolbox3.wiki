The RadianceTest scene tests renderer outputs for consistency with physical radiance units.  It varies things like light intensity, distance between light and target, and distance between target and camera, and checks for expected changes in output magnitude.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTest%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTest%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a point light which emits unit intensity at all wavelengths, shining directly on the face of a square reflector.  The reflector has a matte material with perfect reflectance at all wavelengths.  A camera views the reflector from "above" and at an angle, so that the camera is not collinear with the light and the reflector.

The scene has 5 conditions that affect how much light should reach the reflector and the camera.
 * The "reference" condition establishes a baseline for comparison.  The point light and camera are at "usual" distances from the reflector, and the target appears to the camera at its "usual" brightness and size.
 * The "2xFarLight" condition doubles the distance from the point light to the reflector.  As a consequence, 1/4 of the usual light reaches the reflector, and the reflector appears 1/4 as bright to the camera.
 * The "2xFarCamera" condition restores the point light to its usual distance, but moves the camera to twice its normal distance from the reflector.  The result is that the reflector appears with its usual brightness, but at 1/4 its usual size.
 * The "unitAreaLight" condition restores all objects to their usual locations, but replaces the point light with a diffuse area light.  The area light is a flat circle with unit area, aligned with and directly facing the square reflector.  The area light emits unit radiance at all wavelengths, so that the total light emitted towards the reflector is approximately the same as in the "reference" condition.  The reflector appears at its usual brightness and size.
 * The "halfAreaLight" condition reduces the surface area of the area light by half.  The reflector appears at half its usual brightness.

For PBRT and Mitsuba, the results of all conditions are consistent with physical expectations.

#### Rendering
The script `MakeRadianceTest.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/RadianceTest/MakeRadianceTest.m
```

#### Figure
The script `MakeRadianceTestFigure.m` produces a summary of results from the  RadianceTest conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RadianceTest/RadianceTestFigure.png]]

Renderings and data from each condition are shown in separate rows.  The column on the left shows renderings from PBRT.  The middle column shows renderings from Mitsuba.  The renderers produce similar renderings.

The column on the right shows spectral power at one wavelength, across the width of each rendering, at the location of the dashed orange or blue line.  The spectral power has a central plateau in all conditions.  The width and height of the plateau are consistent with the physical expectations for each condition: remaining constant or shrinking by a factor of 2 or 4 compared to the "reference condition", as described above.