**Note**: this page is under construction and parts of it are in rough draft form.

The Interior example uses a Blender scene created by [Nextwave Multimedia](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  It contains more objects than other example scenes, and it required some extra steps before it could be rendered with RenderToolbox3.

This page describes the extra steps in the hope that they will be useful for rendering this and other complex, third-party scenes.

The Interior scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/Interior/
```
Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28PBRT%29.png]]

_Above, PBRT rendered the Interior scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/Interior%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior scene._

#### Overview
This Interior scene required some extra steps before rendering because it is more complex than other example scenes, and because it came from Nextwave Multimedia instead of being created by the RenderToolbox3 team.

The rendering process included a Web browser, Blender, and Matlab, with some special RenderToolbox3 functions.

If you are trying to render a complex scene or one that came from a third party, you might want to look over these steps and see if something looks useful.

##### Download from Nextwave (web browser)
The Interior example scene started with a free Blender model from Nextwave Multimedia.  Thanks to Nextwave for making lots of free Blender models available!

As of December 2012, the free Blender models are posted at the [Nextwave website](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  The Interior scene used the model called _3D Architectural and Interior view_.  The download link should give you a file called `interior.zip`.  Unzipping the file should give you some folders, including `interior/source/interio.blend`.  ("interio" might be a typo).

##### View the Model (Blender)
If you open `interio.blend` in Blender, you can see what the scene looks like.  It has some chairs, lights, and wall hangings inside a closed room.  The preview view might start out as an extreme closeup of a spherical hanging lamp.  Use the mouse to move around, or hit `0` on the numpad to see what the camera would see.

For the steps below, it was helpful to use Blender's scene object **outliner**.  This is a list of all the objects in the scene.  You can make any Blender view panel show the **outliner** by clicking the lower-leftmost icon in the panel and choosing "Outliner".

**Note**: for more tips about using Blender, you can try [Blender Cookie](http://cgcookie.com/blender/). In particular, see the [Getting Started videos](http://cgcookie.com/blender/get-started-with-blender/).

##### Tweak the Camera (Blender)
The camera in this scene uses some Blender features that interfere with RenderToolbox3.  You would need to tweak it before exporting to Collada.

First, you would need to turn off the "AutoTrack" feature, which constrains what the camera can look at.
  * In the  **outliner**, select the `Camera` object by clicking it.
  * In the object properties panel, choose the "Object Constraints" tab.  The icon for this tab looks like two links of chain.
  * There should be a constraint named "AutoTrack".  Click the `X` to the right of the name to delete the constraint.
  * Save the Blender file.
Now the camera will look wherever you point it.

Next, you would need to turn off camera animation, which can cause the camera to move each time you open the Blender file.
  * In the  **outliner**, expand the `Camera` object by clicking on the nearby `+` sign.
  * Right click on the item called `Animation` and select "Unlink Action".  
  * Save the Blender file.
Now the camera will stay where you put it, each time you open Blender.

Finally, you would need to position the camera for a good view.
  * In the  **outliner**, select the `Camera` object by clicking it.
  * In the object properties panel, choose the "Object" tab.  The icon for this tab looks like a cube.
  * Type in transformation values that put the camera where you want it.  These values look pretty good:
    * Location:
      * X: -30
      * Y: -30
      * Z: 10
    * Rotation:
      * X: 85
      * Y: 0
      * Z: -30
  * Save the Blender file.

Now the camera should be ready to export to Collada and RenderToolbox3.

##### Remove Redundant Materials (Blender)
Some of the scene objects have multiple materials assigned to them.  This causes PBRT and Mitusba to disagree about how to render the objects.

To remove extra materials:
  * In the **outliner**, select a shape by clicking it.  `Cube.024` and `Cube.038` are two shapes that have multiple materials.
  * In the object properties panel, choose the "Object" tab.  The icon for this tab looks like a checkered circle.
  * There should be a list of materials assigned to the selected shape.  Click the `-` sign on the right side of the list, to delete all of the materials but one.
  * Save the Blender file.

Now the shapes should render consistently with PBRT and Mitsuba.  There might be other shapes besides `Cube.024` and `Cube.038` that have multiple materials.  These two are obvious because they represent wall hangings in the interior scene.

##### Move Lights (Blender)
The Interior scene has a few spot lights placed inside the room.  They do not fully illuminate the room.  Even when rendered with a "path" integrator that allows light to reflect among objects in the scene, renderings that use just the spot lights look dark and dominated by grainy artifacts.

Blender solves this problem with ambient lights that light up the whole scene.  But RenderTooblox3 does not use ambient lights because they are unrealistic.  Instead, RenderToolbox3 converts ambient lights into point lights.

In order to get the benefit of these converted ambient lights, you would have to make sure they are placed inside the room.
  * In the  **outliner**, select an ambient light by clicking on it.  The ambient lights are numbered `lamp.002` through `lamp.008`.
  * In the object properties panel, choose the "Object" tab.  The icon for this tab looks like a cube.
  * Type in transformation values that put the light somewhere inside the room.  For example, this would place a light in one corner of the room:
    * Location:
      * X: 15
      * Y: 20
      * Z: 10
  * Save the Blender file.

You could also change the type of each light from "ambient" to "point".  This is optional because RenderToolbox3 can make the change automatically.  See **Extract Supported Scene Elements (Matlab)**, below.

##### Export a Collada File (Blender)
Now the scene would be ready for RenderToolbox3.  You would export a Collada file with **File** -> **Export** -> **COLLADA (.dae)**.

##### Remove Non-Standard Characters (Matlab)
Blender files and Collada files can contain characters from beyond the basic set of 7-bit ASCII characters.  But some RenderToolbox3 functions will fail when they encounter non-basic characters.  This seems to be inherent in the Java XML DOM functions that come with Matlab.

`RemoveNonASCIICharacters()` can help, by stripping out all the non-basic characters from a file:
```
% write a new file called basicFile to use instead of the original wildFile
basicFile = RemoveNonASCIICharacters(wildFile);
```

##### Extract Supported Scene Elements (Matlab)
Blender and Collada define lots of scene elements that RenderToolbox3 doesn't support.  Some of these are unrealistic elements like ambient lights.  Others, we expect to support in the future, like textures.  Unsupported elements can cause RenderToolbox3 to fail, or cause PBRT and Mitsuba to behave inconsistently.

'CreateReducedColladaScene()` can help by extracting elements from a Collada file that RenderToolbox3 does support, and leaving out the rest.
```
% write a new file called supportedFile to use instead of the original colladaFile
supportedFile = CreateReducedColladaScene(colladaFile);
```

The new `supportedFile` would contain point lights in place of ambient lights (if any).  It would not contain unsupported scene elements like "animations", "controllers", and "physics models".

##### Generate a Default Mappings File (Matlab)
The Interior scene contains many shapes and lights with uninformative names like `Cube.057` and `Lamp.009`.   It would be tedious and error-prone to write a mappings file by hand that specifies reflectance and emission spectra for all of these objects.

`WriteDefaultMappingsFile()` can help, by writing a mappings file that specifies a default definition for each material, and a default spectrum for each light.
```
% write a new mappings file that works with the given Collada file
mappingsFile = WriteDefaultMappingsFile(colladaFile);
```

The new `mappingsFile` would contain the id of each material and each light in the scene.  You would be able to customize each object without having to remember the id you used in Blender, or having to read the raw Collada XML text.

##### Render (Matlab)
Following the tweaks in Blender and Collada processing in Matlab, the scene should be ready to render with RenderToolbox3.

The script `(path-to-RenderToolbox3)/ExampleScenes/Interior/MakeInterior.m` looks for a Collada file, processes it for compatibility with RenderToolbox3, generates a default mappings file, then renders the scene.

You might notice noisy specks in the renderings, from both Mitsuba and PBRT.  These are the result of rendering the scene with a path-tracing integrator, which allows for realistic interreflections but also allows noise artifacts.  Rendering with more samples per pixel should reduce the noise, but takes a longer.

For reference, these renderings used 512 samples per pixel.  Mitsuba took about 10 minutes to render, and PBRT took about 80 minutes, on an iMac with a 4-core 2.7GHz Intel Core i5 processor and 4GB of 1333 MHz DDR3 RAM.