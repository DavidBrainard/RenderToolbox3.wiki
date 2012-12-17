The Interior example uses a Blender scene created by [Nextwave Multimedia](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  It contains more shapes and lights than other example scenes, and requires some tweaking in Blender before it can be rendered with RenderToolbox3.

The scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/Interior/
```
Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28PBRT%29.png]]

_Above, PBRT rendered the Interior interior scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior interior scene._

#### Workflow

##### Download from Nextwave
 - download the Blender file

##### Stuff in Blender
 - open the Blender file in Blender
 - turn off things like "autotrack" for the Blender camera
 - de-animate the camera so that Blender would remember where I put it
 - move the camera for a better view
 - make sure each object has only one material associated with it
 - move all the lights to the interior of the room
 - export a Collada file

##### Stuff in Matlab
 - filter the Collada file text to include only ASCII 7-bit characters
 - filter the Collada file to contain only camera, simple lights, and geometry.
 - generate a default mappings file
 - render
