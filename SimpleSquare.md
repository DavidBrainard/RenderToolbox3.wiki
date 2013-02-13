The SimpleSquare scene tests a simple rendering principle: that the apparent color of an object should result from the product of the object's reflectance spectrum and spectrum of illumination impinging on the object.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSquare/SimpleSquare%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSquare/SimpleSquare%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a square planar matte reflector, directly facing the camera.  A point light using the CIE D65 "daylight" emission spectrum sits behind the camera.  Although the light, camera, and reflector are collinear, the light is able to illuminate the reflector, and the camera casts no shadow. 

The scene has 24 conditions that vary the reflectance of the the reflector.  Each condition uses a different reflectance spectrum from the Macbeth Color Checker chart.

By visual inspection, the PBRT and Mistuba renderings are similar.

#### Rendering
The script `MakeSimpleSquare.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/SimpleSquare/MakeSimpleSquare.m
```

#### Figure
The script `MakeSimpleSquareFigure.m` produces a summary of results from the  SimpleSquare conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSquare/SimpleSquareFigure.png]]

The montage at the top of the figure is an sRGB representation of PBRT, Mitsuba, and "reference" output spectra, all interleaved for side-by-side comparison.  The PBRT and Mitsuba portions were obtained directly from the renderers and converted to sRGB.  The "reference" patches in the center of each colored square were obtained by multiplying the D65 illuminant spectrum with the reflectance of each square, and filling the patch with an sRGB representation of the product.

