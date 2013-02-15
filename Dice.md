The Dice scene wraps a texture around dice that are roughly cube-shaped.  Since the dice are modeled with smooth edges and indented "pips", the texture wrapping requires a custom UV map. 

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28PBRT%29.png]]

_Above, PBRT rendered the scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the scene._

#### Description
The scene contains 4 dice in mid-roll, tumbling over a flat brown plane.  Two white lights illuminate the dice, one from above and one from near the camera.  The camera sits near the plane.

The dice use a matte material with diffuse reflectance taken from a custom image, based on a UV "layout" template that Blender created.  The template contains grid lines that correspond to UV coordinates.  The template was customized for this scene with blue-filled grid squares and red "pips".

Here is the customized texture image:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/DiceUVColored.png]]

#### Rendering
The script `MakeDice.m` produced the images above.  It is located at here:
```
(path-to-RenderToolbox3)/ExampleScenes/Dice/MakeDice.m
```
