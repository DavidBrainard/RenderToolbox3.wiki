**Note:** I recently updated this scene and added some new renderings.  Some of the text is inaccurate, for the moment.

The Interior example scene uses a Blender model created by [Nextwave Multimedia](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  It contains more objects than other example scenes, and it required some extra steps before it could be rendered with RenderToolbox3.

This page describes the extra steps.  These steps may be useful for rendering other scenes as well.

This page assumes you are already somewhat familiar with Blender and RenderToolbox3.  See [[Getting Started]] for some Blender basics.  See [[MaterialSphere Example Scene]] and [[ColorChecker Dragon Example Scene]] for more about RenderToolbox3.

The Interior scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/Interior/
```
Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-large-path%20%28PBRT%29.png]]

_Above, PBRT rendered the Interior scene with the path-tracing integrator._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-large-path%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior scene with the path-tracing integrator._

#### Overview
The Interior scene required some extra steps before rendering with RenderToolbox3.  Some steps addressed the unusually large number of objects in the scene.  Some steps addressed the fact that the scene was not originally intended for use with RenderToolbox3.

The extra steps involved web browsing, Blender, and Matlab.

##### Download from Nextwave (web browser)
The Interior example scene started with a free Blender model from Nextwave Multimedia.  Thanks to Nextwave for making lots of free Blender models available!

As of December 2012, the free Blender models are posted at the [Nextwave website](http://www.nextwavemultimedia.com/html/3dblendermodel.html).  The Interior scene used the model called _3D Architectural and Interior view_.  The download link at that site should give you a file called `interior.zip`.  Unzipping the file should give you some folders, including `interior/source/interio.blend` ("interio" might be a typo for "interior".  It is also Basque for "inside".).

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/wavefront-3D-Architectural-and-Interior-View.jpg]]

##### View the Model (Blender)
If you open `interio.blend` in Blender, you can see what the scene looks like.  It has some chairs, lights, and wall hangings inside a closed room.  The Blender preview view might start out as an extreme closeup of a spherical hanging lamp.  Use the mouse to move around, or hit `0` on the numpad to see what the camera would see.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/closeup-preview.png]]

For the steps below, it was helpful to use Blender's scene object **outliner**.  This is a list of all the objects in the scene.  You can make any Blender view panel show the **outliner** by clicking the lower-leftmost icon in the panel and choosing "Outliner".

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/outliner.png]]

**Note**: We used Blender version 2.63.  For more tips about using Blender, you can try [Blender Cookie](http://cgcookie.com/blender/). In particular, see the [Getting Started videos](http://cgcookie.com/blender/get-started-with-blender/).

##### Tweak the Camera (Blender)
The camera in this scene uses some Blender features that interfere with RenderToolbox3.  You would need to tweak it before exporting to Collada.

First, you would need to turn off the "AutoTrack" feature, which constrains what the camera can look at.
  * In the  **outliner**, select the `Camera` object by clicking it.
  * In the object properties panel, choose the "Object Constraints" tab.  The icon for this tab looks like two links of chain.
  * There should be a constraint named "AutoTrack".  Click the `X` to the right of the name to delete the constraint.
  * Save the Blender file.
Now the camera will look wherever you point it.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/AutoTrack.png]]

Next, you would need to turn off camera animation, which can cause the camera to move each time you open the Blender file.
  * In the  **outliner**, expand the `Camera` object by clicking on the nearby `+` sign.
  * Right click on the item called `Animation` and select "Unlink Action".  
  * Save the Blender file.
Now the camera will stay where you put it, each time you open Blender.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/animation.png]]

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

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/camera-location.png]]

Now the camera should be ready to export to Collada and RenderToolbox3.

##### Remove Redundant Materials (Blender)
Some of the scene objects have multiple materials assigned to them.  This causes PBRT and Mitusba to disagree about how to render the objects.

To remove extra materials:
  * In the **outliner**, select a shape by clicking it.  `Cube.024` and `Cube.038` are two shapes that have multiple materials.
  * In the object properties panel, choose the "Object" tab.  The icon for this tab looks like a checkered circle.
  * There should be a list of materials assigned to the selected shape.  Click the `-` sign on the right side of the list, to delete all of the materials but one.
  * Save the Blender file.

Now the shapes should render consistently with PBRT and Mitsuba.  There might be other shapes besides `Cube.024` and `Cube.038` that have multiple materials.  These two are obvious because they represent wall hangings in the interior scene.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/materials.png]]

##### Move Lights (Blender)
The Interior scene has a few spot lights placed inside the room.  They do not fully illuminate the room.  Even when rendered with the path-tracing integrator that allows light to reflect among objects in the scene, renderings that use just the spot lights look dark and dominated by grainy artifacts.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct-spots-only%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path-spots-only%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior scene with only spot lights inside the room.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and image noise._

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

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/lights.png]]

You could also change the type of each light from "ambient" to "point".  This is optional because RenderToolbox3 can make the change automatically.  See **Extract Supported Scene Elements (Matlab)**, below.

##### Export a Collada File (Blender)
Now the scene would be ready for RenderToolbox3.  You would export a Collada file with **File** -> **Export** -> **COLLADA (.dae)**.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/export.png]]

##### Remove Non-Standard Characters (Matlab)
Blender files and Collada files can contain characters from beyond the basic set of 7-bit ASCII characters.  But some RenderToolbox3 functions will fail when they encounter non-basic characters.  This seems to be inherent in the Java XML DOM functions that come with Matlab.

`RemoveNonASCIICharacters()` can help, by stripping out all the non-basic characters from a file:
```
% write a new file called basicFile to use instead of the original wildFile
basicFile = RemoveNonASCIICharacters(wildFile);
```

##### Extract Supported Scene Elements (Matlab)
Blender and Collada define lots of scene elements that RenderToolbox3 doesn't support.  Some of these are unrealistic elements like ambient lights.  Others, we expect to support in the future, like textures.  Unsupported elements can cause RenderToolbox3 to fail, or cause PBRT and Mitsuba to behave inconsistently.

`CreateReducedColladaScene()` can help by extracting elements from a Collada file that RenderToolbox3 does support, and leaving out the rest.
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
The script `MakeInterior.m` produced the large renderings at the top of this page.  The script looks for an `interio.dae` Collada file as described above.  It applies some special RenderToolbox3 functions, also described above.  Then it renders the scene with PBRT and Mitsuba.

These large renderings used the direct-lighting integrator, which produces clean images but does not allow realistic reflections among objects.  For comparison, here is the same scene with the direct-lighting integrator, and with the path-tracing integrator that allows reflections.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct%20%28PBRT%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path%20%28PBRT%29.png]]

_Above, PBRT rendered the well-lit Interior scene.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and image noise._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct%20%Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the well-lit Interior scene.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and image noise._

The path-tracing renderings have noisy specs in them.  This is because path tracing increases rendering complexity, which demands more light samples to get a good estimate of what the scene should look like.  These small renderings all used 512 samples per pixel.  Rendering with more light samples per pixel should reduce the noise, but it would take a lot longer.

Here are some rendering times for large renderings (640x480 pixels) of the Interior scene.  The rendering computer was an iMac with a 4-core 2.7GHz Intel Core i5 processor and 4GB of 1333 MHz DDR3 RAM.
  * With the direct-lighting integrator and 512 samples per pixel, Mitsuba took about 3 minutes to render, and PBRT took about 56 minutes.
  * With the path-tracing integrator and 512 samples per pixel, Mitsuba took about 10 minutes to render, and PBRT took about 80 minutes.