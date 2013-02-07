The Interreflection scene demonstrates how light reflecting between scene objects affects apparent object colors, and how renderers can control reflections.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interreflection/Interreflection%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interreflection/Interreflection%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains two square panels, arranged in a "V".  One panel has white diffuse reflectance and the other has blue diffuse reflectance.  The camera and a point light sit outside the "V", so as to view the interior angle.

The scene has 3 conditions that affect how light reflects between the panels.  In the "reference" condition, the scene is rendered with a path tracing integrator, which allows light to reflect back and forth between the panels, and the white panel acquires some "blueness" from the blue panel.  In the "short path" condition, the scene is rendered with direct lighting only, so that the renderers do not permit reflection between panels, and the white panel acquires no "blueness".  In the "convex" condition, the panels are rotated so that the camera views their exterior angle instead of their interior angle.  Even with the path tracing integrator, there is no opportunity for light to reflect between panels, and the white panel acquires no "blueness".

#### Rendering
The script `MakeInterreflection.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Interreflection/MakeInterreflection.m
```

#### Figure
The script `MakeInterreflectionFigure.m` produces a summary of results from the 3 Interreflection conditions.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interreflection/InterreflectionFigure.png]]

