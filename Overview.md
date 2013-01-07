RenderToolbox3 is a set of [Matlab](http://www.mathworks.com/products/matlab/) tools that facilitates 3D rendering with physically-based renderers.  It emphasizes batch-rendering of the same basic scene multiple times, with some scene variables changing with each rendering.

A particular focus is on easy manipulation of surface spectral reflectances, surface materials, and illuminant spectral power distributions.  One target application for the toolbox is visual psychophysics, where often manipulating these variables is of experimental interest.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

_Above, the renderer PBRT rendered a dragon scene, 4 times, with the dragon's material as a variable._

## Workflow
A typical RenderToolbox3 workflow starts with scene **modeling**, continues with **batch processing** of the scene file, and finishes with **rendering** of the scene to produce images.  This requires a few different applications and files.

#### Modeling
Most scenes start life in a 3D modeling application, which allows the user to define a 3D scene which contains a camera, lights, shapes, and materials.  The modeling application also lets the user save a scene file.

RenderToolbox3 uses [Collada](http://www.khronos.org/collada/) scene files.  Collada is an XML-based, open standard for specifying 3D models.

[Blender](http://www.blender.org/) is a nice, open-source 3D modeling application that can export Collada files.  We developed RenderToolbox3 with Blender in mind.

#### Batch Processing
RenderToolbox3 has a "batch renderer", which runs in Matlab.  The batch renderer can copy and modify a scene file before passing it on to a renderer.  The inputs to the batch renderer are the Collada scene file, a "conditions file", and a "mappings file".

The conditions file is a user-defined text file that uses the RenderToolbox3 [[Conditions File Format]].  It contains variables and values which can modify the scene or affect how the scene is rendered.  It also determines how many variants of the scene to render.

The mappings file is a user-defined text file that uses the RenderToolbox3 [[Mappings File Format]].  It specifies how to take variables from the conditions file and apply them to the scene file.  For example, a variable named "surfaceColor" could be applied to a material, and a variable named "lightColor" could be applied to a light source.

#### Rendering
RenderToolbox3 can use two different physically-based renderers: [PBRT](http://pbrt.org/) and [Mitsuba](http://www.mitsuba-renderer.org/).  Both are open-source.  After batch processing, one renderer or both can render the scene to produce an image.

RenderToolbox3 works with sampled spectra, as opposed to RGB colors.  This requires special multi-spectral builds of the renderers.  We have pre-built versions of [PBRT](http://color.psych.upenn.edu/rtb/downloads/pbrt.zip), and [Mitsuba](https://github.com/downloads/DavidBrainard/RenderToolbox3/Mitsuba.app.zip) which should work with OS X 10.6 or later.  We also have instructions for [[Building Renderers]].

The output of either renderer will be multi-spectral image files, which are difficult to visualize.  RenderToolbox includes tools for converting multi-spectral images to XYZ and sRBG color.  Many of these are borrowed from the [Psychophysics Toolbox](http://psychtoolbox.org/HomePage).

RenderToolbox3 also has tools for combining multiple multi-spectral images into a single montage.

## Example: ColorChecker Dragons
A montage of 24 ["Color Checker"](http://www.babelcolor.com/main_level/ColorChecker.htm) dragons represents the typical RenderToolbox3 workflow:
* **Modeling** The scene was modeled in Blender and saved in a Collada file, which included a camera, lights, a floor, walls, and a 3D dragon model.
* **Batch Processing** A conditions file specified 24 "Color Checker" colors.  A mappings file associated the colors with the dragon's surface material.  The batch renderer copied and modified the scene file 24 times, once for each color.
* **Rendering** Each renderer produced 24 multi-spectral images, one for each color.  Each batch of 24 was condensed into a single sRGB montage.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

_Above, PBRT rendered a dragon scene, 24 times, with the dragon's color as a variable._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered a dragon scene, 24 times, with the dragon's color as a variable._

## Getting Started
You can find instructions for [[Installing RenderToolbox3]] and [[Getting Started]] here on the wiki.