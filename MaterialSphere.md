The MaterialSphere scene renders a sphere in three different materials.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/MaterialSphere/MaterialSphere%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/MaterialSphere/MaterialSphere%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains a sphere shape illuminated by a point light.  It renders the sphere 3 times, each time with a different material: red matte, green Ward material, and gold metal.  Note that PBRT and Mitsuba use different microfacet models, so their "metals" are not exactly the same.

#### Rendering
The script `MakeMaterialSphere.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/MaterialSphere/MakeMaterialSphere.m
```

#### Bump Map Variant
MaterialSphereBumps is a variant of the MaterialSphere scene that adds bumps to the sphere.  The bumps are taken from an image of the earth and applied to the sphere as a [bump map](https://en.wikipedia.org/wiki/Bump_mapping).  Note that PBRT and Mitsuba seem to treat bump maps differently, so their bumps are not the same size and shape.

The script `MakeMaterialSphereBumps.m` produces the variant images below.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/MaterialSphere/MaterialSphereBumps%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/MaterialSphere/MaterialSphereBumps%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._