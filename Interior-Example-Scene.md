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

##### Improve Lighting (Blender)
The Interior scene has a few spot lights placed inside the room.  They do not fully illuminate the room.  Even when rendered with the path-tracing integrator that allows light to reflect among objects in the scene, renderings that use just the spot lights look dark and dominated by grainy artifacts.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct-spots-only%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path-spots-only%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Interior scene with only spot lights inside the room.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and image noise._

Blender solves this problem with ambient lights that light up the whole scene.  But RenderTooblox3 does not use ambient lights because they are unrealistic.

Instead, we added large area lights to the scene, like large picture windows.  These are outlined in orange in the screenshot below:

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/area-lights.png]]

These "area lights" are really just rectangular meshes.  We can't use Blender's native area light functionality, because these do not survive the Collada export process.  Instead, we just create meshes and given them useful names.  Later, in the RenderToolbox3 mappings file, we will "bless" these meshes with area light functionality.

The are light on the right sits directly behind the camera, so we called this one `CameraLight`.  The other area light sits in front of an existing wall, so we called it `WallLight`.  Note that in Blender, an "object" is not the same things as a "mesh".  You can see the mesh associated with an object using the **outliner**.  Make sure the **mesh** has a useful name.  The mesh is what RenderToolbox3 can "bless" as an area light.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/area-light-mesh-names.png]]

We also added a point light near the ceiling, in the corner of the room farthest from the camera.  This is called `SneakyPoint` because its light sneaks around the wall in that corner.

##### Export a Collada File (Blender)
Now the scene would be ready for RenderToolbox3.  You would export a Collada file with **File** -> **Export** -> **COLLADA (.dae)**.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/blender/export.png]]

##### Generate a Mappings File (Matlab)
The Interior scene contains many shapes and lights with uninformative names like `Cube.057` and `Lamp.009`.   It would be tedious and error-prone to write a mappings file by hand that specifies reflectance and emission spectra for all of these objects.

`WriteDefaultMappingsFile()` can help, by writing a mappings file that specifies a default definition for each material, and a default spectrum for each light.
```
% write a new mappings file that works with the given Collada file
mappingsFile = WriteDefaultMappingsFile(colladaFile);
```

The new `mappingsFile` contains the id of each material and each light in the scene.  You can customize each object without having to remember the id you used in Blender, or having to read the raw Collada XML file.

By default, materials come out with arbitrarily chosen Color Checker spectra:
```
Material_001-material:material:matte
Material_001-material:diffuseReflectance.spectrum = mccBabel-11.spd

Material_002-material:material:matte
Material_002-material:diffuseReflectance.spectrum = mccBabel-12.spd

Material_003-material:material:matte
Material_003-material:diffuseReflectance.spectrum = mccBabel-13.spd
``

Lights all come out with the CIE D65 "daylight" spectrum.  For example:
```
Lamp_009-light:light:spot
Lamp_009-light:intensity.spectrum = D65.spd

SneakyPoint-light:light:point
SneakyPoint-light:intensity.spectrum = D65.spd
```

We need to "bless" the area light meshes created above with light-emitting functionality.  For this, we can use RenderToolbox3 generic mappings:
```
Generic {
    CameraLight-mesh:light:area
    CameraLight-mesh:intensity.spectrum = D65.spd

    WallLight-mesh:light:area
    WallLight-mesh:intensity.spectrum = D65.spd
}

The actual mappings file used for this scene is `InteriorMappings.txt`.  It contains modifications like these, plus a few others.

##### Render (Matlab)
The script `MakeInterior.m` produced the renderings on this this page.  The script looks for an `interio.dae` Collada file as described and modified above.  It renders the scene with PBRT and Mitsuba, with conditions that vary the image size, light transport integrator, and lighting.

The direct-lighting integrator is the quickest.  It produces clean images but does not allow realistic reflections among objects.  This results in more shadows and shadows with sharp edges.  The path-tracing integrator takes a lot longer, but produces images that look lighter and more natural.  It forces a tradeoff between long rendering times and noisy image artifacts.

Here are direct-lighting and path-tracing renderings side-by-side, from PBRT and Mitsuba:

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct%20%28PBRT%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path%20%28PBRT%29.png]]

_Above, PBRT rendered the well-lit Interior scene.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and some graininess._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-direct%20%28Mitsuba%29.png]]
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Interior/render/interior-small-path%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the well-lit Interior scene.  Left, direct-lighting with no reflections.  Right, path-tracing with reflections and some graininess._

The path-tracing renderings are slightly grainy, but generally look brighter and more natural than the direct-lighting renderings.

The cost of the path-tracing was increased rendering time.  For reference, these images were rendered at 320x240 pixels, with 512 lighting samples per pixel.  The rendering computer was an iMac with a 4-core 2.7GHz Intel Core i5 processor and 4GB of 1333 MHz DDR3 RAM:
  * Mitsuba's direct-lighting took about 1 minute to render, path-tracing took about 2 minutes.
  * PBRT's direct-lighting took about 2 minute to render, path-tracing took about 22 minutes.

The larger images at the top of this page (640x480 pixels) took much longer.