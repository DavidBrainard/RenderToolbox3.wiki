The Checkerboard scene makes a test pattern that might be useful for calibrating viewing apparatuses.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Checkerboard/Checkerboard%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Checkerboard/Checkerboard%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a square planar "board" made of matte material.  The board uses a "checkerboard" texture that varies the reflectance of the board between two spectra, in a 2-dimensional tessellation of alternating squares.  The camera is aligned with the board and views it so that the viewing axis is perpendicular to the board and passes through its center.  A "sun" light is also aligned with the board so that its parallel rays are perpendicular to the board's surface.  The "sun" light uses the CIE D65 "daylight" spectrum.  Although the "sun", camera, and board are collinear, the camera does not cast any shadow.

Several parameters of the scene are "broken out" for easy modification.  These are:
 * `viewingDistance` the distance from the camera to the board, in arbitrary units
 * `fov` the horizontal field of view of the camera, in degrees
 * `boardSize` the length of each side of the board, in arbitrary units
 * `nAcross` the number of checks across each row of the checkerboard texture
 * `nDown` the number of checks down each column of the checkerboard texture

#### Rendering
The script `MakeCheckerboard.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Checkerboard/MakeCheckerboard.m
```
Users may specify values for the "broken out" scene parameters in `MakeCheckerboard.m`.  The script will automatically write a [conditions file](Conditions File Format) that contains these values.