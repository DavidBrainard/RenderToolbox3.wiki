It can be cumbersome to work with area lights with Blender, Collada, and RenderToolbox3.  For example, if you create an area light in Blender, export your scene to Collada, and render it using RenderToolbox3, the area light will show up as a point light.

But you _can_ render arbitrary area lights in RenderToolbox3.  This page gives some advice about how.

### The Problem
There two main reasons why it's hard to work with area lights:
 - As of Collada 1.5, Collada does not have native support for area lights (see [Collada 1.5 schema](http://www.khronos.org/files/collada_schema_1_5), and [Collada 1.4 schema reference card](http://www.khronos.org/files/collada_reference_card_1_4.pdf)).  
 - As of Blender 2.6, area lights can only have flat square or rectangular shapes (see [Blender docs](http://wiki.blender.org/index.php/Doc:2.6/Manual/Lighting/Lamps/Area)).  But renderers like PBRT and Mitsuba can use area lights with arbitrary 3D shapes.
 - As of Blender 2.6, Blender's Collada exporter exports area lights as point lights, and stores the area-related data inside custom <extra> elements.

RenderToolbox3 does't support <extra> elements because this would introduce a dependency on Blender, as opposed to the Collada standard itself. Also, even if RenderToolbox3 did support Blender's <extra> elements, it could not control whether a particular renderer, like Mitsuba, supports <extra> elements.

In short, Blender and Collada don't support area lights in a way that's general, or that can take full advantage of renderers like PBRT and Mitsuba.

### One Solution
Once solution is to model area lights as a regular mesh objects, since there is no problem specifying an arbitrary mesh in Blender and having it exported via Collada.  Then in the RenderToolbox3 mappings file, you can "bless" the mesh objects area light, specify their illuminant spectra, and let PBRT or Mitsuba render the area lights in full splendor.

The [[Dragon]] example scene provides an example of this solution.  The Dragon parent scene specifies a square mesh and a disk mesh, as shown in this Blender screenshot:

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/Dragon-area-light.png]]

Note that the shape objects for each light has the same name as its underlying mesh data (`LightX` -> `LightX`, and `LightY` -> `LightY`).  This makes it easier to work with the meshes in the mappings file.



### A Possible Alternative