The SpectralIllusion scene produces a color illusion similar to an illusion seen [here](http://www.curiouser.co.uk/illusions/lotto/colour.htm), by Lotto and Purves.  The illusion relies on the rendering principle that apparent object color follows from the product of reflectance and illuminant spectra, as tested in the [[SimpleSquare]] scene.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SpectralIllusion/SpectralIllusionClever%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a cube, modeled with rounded edges and 3 raised circular "pips": 1 pip on the top face and 2 pips on the front right face.  Each face of the cube has 25 facets made of matte material, with reflectances chosen so that no neighboring facets share a color.  The cube sits on a matte floor with beige reflectance.  

Two lights illuminate the scene.  A yellow "sun" point light is located above, behind, and to the left of the cube and emits with a CIE "daylight" spectrum correlated to 4000K.  A blue "sky" area light occupies a large circular plane above the entire scene and emits with a CIE "daylight" spectrum correlated to 10,000K.  The emission spectra are scaled so that neither light dominates the scene.

The camera views the cube at an oblique angle, so as to view 3 faces of the cube, including one face that is shaded from the "sun" light.

TODO:
 - what is the illusion?  "target" and "destination"
 - how did we make it?
 - note that pixels match, but other parts of the pips might differ slightly

#### Rendering
The script `MakeSpectralIllusion.m` produced the image above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/SpectralIllusion/MakeSpectralIllusion.m
```
#### Figure
`MakeSpectralIllusion.m` also produces a figure that examines the rendering in detail.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SpectralIllusion/SpectralIllusionFigure.png]]

The top of the figure shows renderings of the scene.  The top left rendering is an sRGB representation of an initial rendering, from which a "clever" spectrum was calculated to make the illusion.  The top right rendering is an sRGB representation of the final, "clever" illusion.  It is the same as the larger image at the top of this page.

The bottom of the figure shows the spectral distributions for the target and destination pixels.  The location of the "target" pixel is marked with a blue square in the top left sRGB image.  The location of the "destination" pixel is marked with a green circle.

The topmost plot shows the reflectance spectra specified for the target and destination pixels in the initial rendering, and for the "clever destination" pixel in the final rendering.  The reflectances are all different.

The middle plot shows the spectra of apparent illumination impinging on the cube, at the locations visible to each pixel.  Apparent illumination was calculated for each pixel by dividing the pixel's rendered output spectrum by the reflectance spectrum of the corresponding cube facet.  The apparent illumination at the destination pixel in the initial rendering is approximately the same as the apparent illumination at the "clever destination" pixel in the final rendering.

The bottom plot shows the rendered output spectrum for each pixel, obtained directly from Mitsuba.  The output spectrum of the "clever destination" pixel in the final rendering is the same as the output spectrum of the target pixel in the initial rendering, even though the corresponding cube locations have different reflectances and impinging illuminations.
