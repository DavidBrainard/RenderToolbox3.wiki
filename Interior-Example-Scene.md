**Note**: this page is under construction and parts of it are in rough draft form.

The Interior example uses a Blender scene created by [Nextwave Multimedia](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  It contains more shapes and lights than other example scenes, and required some extra steps before it could be rendered with RenderToolbox3.  These extra steps might apply to other complex scenes and scenes that come from the web.

The scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/Interior/
```
Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28PBRT%29.png]]

_Above, PBRT rendered the Interior scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior scene._

#### Workflow
This Interior scene required some extra steps before rendering because it is more complex than other example scenes, and because it came Nextwave Multimedia instead of being created by the RenderToolbox3 team.

The rendering workflow started in a Web brower, went through Blender and ended with Matlab and RenderToolbox3.

##### Download from Nextwave (web browser)
The Interior example scene starts with a free Blender model from Nextwave Multimedia.  Thanks to Nextwave for making lots of free Blender models available!

From the [Nextwave website](http://www.nextwavemultimedia.com/html/3dblendermodel.html), you can download the Blender model called "3D Architectural and Interior view".  This should give you a file called `interior.zip`.  Unzipping the file should give you some folders, including `interior/source/interio.blend`.

##### View the Model (Blender)
If you open `interio.blend` in Blender, you can see what the scene looks like.  It has some chairs, lights, and wall hangings inside a closed room.  The view might start out as an extreme closeup of a spherical hanging lamp.  Use the mouse to move around, or hit `0` on the numpad to see what the camera would see.

It's helpful to get an "outliner" view of scene objects.  You can change any Blender view panel to outliner by clicking the lower-leftmost icon in the panel and choosing "Outliner".

**Note**: the RenderToolbox3 [[Getting Started]] page has some tips about using Blender, and links to Blender tutorial videos.

##### Tweak the Camera (Blender)
We need to tweak the camera before exporting the scene to Collada and RenderToolbox3.

From the object "outliner", select the Camera object and expand it by clicking on the `+` sign.  Then in the object "properties", choose the "Object Constraints" tab, which has an icon that looks like chain links.  There should be a panel called "AutoTrack".  Click the `X` on the right side of the panel to delete the AutoTrack.  This frees up the camera to look where we point it.  Save the Blender file.

From the object "outliner", select the Camera object and expand it by clicking on the `+` sign.  Right click on the item called "Animation" and select "Unlink Action".  This ensures that the camera position we use will be correctly exported to Collada.  Save the Blender file.

Now the camera will be looking off into space.  In the object "properties", choose the "Object" tab and type in transform values that position the camera nicely.  These values look pretty good:

Location:
  * X: -30
  * Y: -30
  * Z: 10

Rotation:
  * X: 85
  * Y: 0
  * Z: -30

Save the Blender file.

##### Remove Redundant Materials (Blender)
Some of the scene objects have multiple colors assigned to them.  This causes PBRT and Mitusba to disagree about how to render the objects.  To remove extra materials, select an object in the outliner, then choose the "Material" which has a checkered circle tab in the properties panel.  This will show a list of materials for the chosen object.  Click the `-` sign on the right side to delete all but one material.

Cube.024 and Cube.038 are the wall hangings, which have multiple materials.

##### Move Lights (Blender)
The room contains a few spot lights, but even when rendered with interreflections, they are not enough to light up the room.  The scene also contains some "ambient" lights, which are not realistic, and which RenderToolbox3 ignores.

In order to light up the room, we can change some ambient lights to point lights, and move them to the inside of the room.

The ambient lights are named lamp.002 through lamp.008.  Select each one in the outliner, select the "Object" properties panel, and change the location of each light.  For example, the location of the room farthest from the camera is:

Location:
  * X: 15
  * Y: 20
  * Z: 10

You don't actually have to change the ambient lights into point lights, because RenderToolbox3 can do that automatically.  See **Extract Supported Scene Elements (Matlab)**, below.

##### Export a Collada File (Blender)
Now the scene should be ready for RenderToolbox3.  Export a Collada file with **File** -> **Export** -> **COLLADA (.dae)**.

##### Remove Non-Standard Characters (Matlab)
Blender and Collada files can contain characters from beyond the 7-bit ASCII basic set.  But the RenderToolbox3 Scene DOM functions can only handle the basics.  `RemoveNonASCIICharacters()` can help, by stripping out all the non-basic characters.  This might be easier than finding and changing characters by hand.
```
% write a new sceneFile with only basic ASCII characters, and use it instead
sceneFile = RemoveNonASCIICharacters(sceneFile);
```

##### Extract Supported Scene Elements (Matlab)
Blender and Collada can contain lots of scene elements that are not physically-based, or just not supported by RenderToolbox3.  'CreateReducedColladaScene()` can help by extracting elements from a Collada file that RenderToolbox3 does support, and leaving out the rest.
```
% write a new sceneFile that uses only supported scene elements, and use it instead
sceneFile = CreateReducedColladaScene(sceneFile);
```
The new `sceneFile` will ignore fancy scene elements like "controllers" and "animations".  It will also contain point lights in place of any ambient lights.

##### Generate a Default Mappings File (Matlab)
The Interior scene contains many shapes and lights with uninformative names like "Cube.057" and "Lamp.009".  It would be tedious and error-prone to write a mappings file by hand to specify reflectance and emission spectra for all of these objects.  `WriteDefaultMappingsFile()` can help, by producing a mappings file that specifies a default material for each object, and a default spectrum for each light.
```
mappingsFile = WriteDefaultMappingsFile(sceneFile);
```
The new `mappingsFile` will show the id of each material in the given `sceneFile`.  Each material will be defined as matte, and will use one of the ColorChecker spectra found in RederData/Macbeth-ColorChecker.  Likewise, the `mappingsFile` will show the id of each light, and specify daylight spectrum found in RenderData/D65.spd.

##### Render (Matlab)
Following the tweaks in Blender and Collada processing in Matlab, the scene should be ready to render with RenderToolbox3.

The script `(path-to-RenderToolbox3)/ExampleScenes/Interior/MakeInterior.m` looks for a Collada file, processes it for compatibility with RenderToolbox3, generates a default mappings file, then renders the scene.

You might notice noisy specks in the renderings, from both Mitsuba and PBRT.  These are the result of rendering the scene with a path-tracing integrator, which allows for realistic interreflections but also allows noise artifacts.  Rendering with more samples per pixel should reduce the noise, but takes a longer.

For reference, these renderings used 512 samples per pixel.  Mitsuba took about 10 minutes to render, and PBRT took about 80 minutes, on an iMac with a 4-core 2.7GHz Intel Core i5 processor and 4GB of 1333 MHz DDR3 RAM.