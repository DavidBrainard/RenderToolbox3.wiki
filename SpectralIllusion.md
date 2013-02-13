The SpectralIllusion scene produces a color illusion similar to an illusion seen [here](http://www.curiouser.co.uk/illusions/lotto/colour.htm), by Lotto and Purves.  The illusion relies on the rendering principle that apparent object color follows from the product of reflectance and illuminant spectra, as tested in the [[SimpleSquare]] scene.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SpectralIllusion/SpectralIllusionClever%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a cube, modeled with rounded edges and 3 raised circular "pips": 1 pip on the top face and 2 pips on the front right face.  Each face of the cube has 25 facets made of matte material, with reflectances chosen so that no neighboring facets share a color.  The cube sits on a matte floor with beige reflectance.  

Two lights illuminate the scene.  A yellow "sun" point light is located above, behind, and to the left of the cube and emits with a CIE "daylight" spectrum correlated to 4000K.  A blue "sky" area light occupies a large circular plane above the entire scene and emits with a CIE "daylight" spectrum correlated to 10,000K.  The emission spectra are scaled so that neither light dominates the scene.

The camera views the cube at an oblique angle, so as to view 3 faces of the cube, including one face that is shaded from the "sun" light.

Note pixels match, other parts of pips might not quit

#### Rendering
The script `MakeSpectralIllusion.m` produced the image above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/SpectralIllusion/MakeSpectralIllusion.m
```
#### Figure
`MakeSpectralIllusion.m` also produces a figure that examines the rendering in detail.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SpectralIllusion/SpectralIllusionFigure.png]]

The