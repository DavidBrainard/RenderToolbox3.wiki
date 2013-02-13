The SimpleSphere scene compares outputs from three different renderers: PBRT, Mitsuba, and the [Sphere Renderer Toolbox](https://github.com/DavidBrainard/SphereRendererToolbox/wiki).  The Sphere Renderer Toolbox tests rendering principles with a simple implementation, so it is able to validate the outputs from relatively complex renderers.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSphere/SimpleSphere%20%28PBRT%29.png]]

_Above, the Matlab Sphere Renderer rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSphere/SimpleSphere%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSphere/SimpleSphere%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains 

The scene has  conditions 

#### Rendering
The scripts MakeMatlabSimpleSphere.m and `MakeSimpleSphere.m` produced the images above.  They are located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/SimpleSphere/MakeSimpleSphere.m
```

#### Figure
The script `MakeSimpleSphereFigure.m` produces a summary of results from the  SimpleSphere conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/SimpleSphere/SimpleSphereFigure.png]]

Renderings and data from each condition are shown in separate rows.