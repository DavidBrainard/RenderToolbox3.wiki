The Dragon scene contains a detailed mesh model of a dragon, which was produced at [Stanford University](http://graphics.stanford.edu/data/3Dscanrep/) and made available at [MrBlueSummers.com](http://www.mrbluesummers.com/3572/downloads/stanford-dragon-model).

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/Dragon%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/Dragon%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains the dragon model with a beige-looking reflectance, placed in a cube-shaped box with a floor, a ceiling, and 2 walls, each of which uses uniform reflectance.  Two "daylight" area lights illuminate the dragon from the left and right. 

#### Rendering
The script `MakeDragon.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Dragon/MakeDragon.m
```

#### Color Checker Variant
DragonColorChecker is a variant of the Dragon scene.  It renders the scene 24 times, once with each of the  [Color Checker](http://en.wikipedia.org/wiki/ColorChecker) colors as the dragon's diffuse reflectance.

The script `MakeDragonColorChecker.m` produces the variant images below.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Materials Variant
DragonMaterials is a variant of the Dragon scene.  It renders the scene 4 times, once with a different material for the dragon.  The materials are beige matte, blue plastic, silver metal, and clear glass.  Note that PBRT and Mitsuba materials are not all equivalent.  For example, "plastic" materials can have different specular highlights, and "glass" materials behave so differently that they must be rendered with different integrators, producing very different outputs.

The script `MakeDragonMaterials.m` produces the variant images below.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Graded Variant
DragonGraded is a variant of the Dragon scene.  It renders a graded series of dragons, each with a slightly different reflectance spectrum.  In this case, the grading takes 6 steps between two blue-looking Color Checker spectra.

The script `MakeDragonGraded.m` produces the variant images below.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-1%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-2%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-3%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-4%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-5%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonGraded/DragonGraded-6%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered a graded series._