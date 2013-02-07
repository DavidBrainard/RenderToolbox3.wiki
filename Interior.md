The Interior scene renders a furnished room based on a Blender model created by [Nextwave Multimedia](http://www.nextwavemultimedia.com/html/3dblendermodel.html).

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/large-path-pbrt.png]]

_Above, PBRT rendered the scene with the path tracing integrator._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/large-path-mitsuba.png]]

_Above, Mitsuba rendered the scene with the path tracing integrator._

#### Description
The scene contains many objects in a closed space, so it looks better and brighter and when rendered with a path tracing integrator, as opposed to a direct lighting integrator.

It would be laborious and error-prone to assign materials and reflectance spectra to all of the objects in this scene, by hand, in a mappings file.  Instead this scene uses an automatically-generated mappings file that assigns a matte material and a Color Checker reflectance spectrum to each object. 

#### Rendering
The script `MakeInterior.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Interior/MakeInterior.m
```