The Dice recipe wraps a bitmap texture around modeled dice that are roughly cube-shaped.  Since the dice are modeled with smooth edges and indented "pips", the texture wrapping requires a custom UV map. 

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The parent scene contains 4 dice in mid-roll, tumbling over a flat plane.  Two white lights illuminate the dice, one from above and one from near the camera.  The camera sits near the plane.

The dice are manipulated to use a matte material with diffuse reflectance taken from an image file, based on a UV "layout" template that Blender created.  The template contains grid lines that correspond to UV coordinates.  The template was "colored in" for this scene with blue-filled grid squares and red "pips".

The flat plane is manipulated to use a brown-looking multi-spectral refelctance.

Here is the customized texture image:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/DiceUVColored.png]]

#### Rendering
The executive script `MakeDice.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Dice/MakeDice.m
```
