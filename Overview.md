Render Toolbox 3 is a set of Matlab tools that facilitate 3D scene rendering with physically-based renderers.  It also supports batch-rendering of the same scene multiple times, with variables changing each time.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

Above, the dragon scene was rendered with the PBRT renderer, 4 times, with the dragon's material as a variable.

## Workflow
A typical Render Toolbox 3 workflow starts with scene **modeling**, continues with **batch processing** of the scene file, and finishes with **rendering** of the scene to produce images.  This requires a few different applications and files.

#### Modeling
Most scenes start life in a 3D modeling application, which allows the user to define a 3D scene which contains a camera, lights, shapes, and materials.  The modeling application also lets the user save a scene file.

Render Toolbox 3 uses [Collada](https://collada.org/mediawiki/index.php/COLLADA) scene files.  Collada is an XML-based, open standard for specifying 3D models.

[Blender](http://www.blender.org/) is a nice, open-source 3D modeling application that can export Collada files.  We developed Render Toolbox 3 with Blender in mind.

#### Batch Processing
Render Toolbox 3 has a "batch renderer", which runs in [Matlab](http://www.mathworks.com/products/matlab/).  The batch renderer can copy and modify a scene file before passing it on to a renderer.  The inputs to the batch renderer are the Collada scene file, a "conditions file", and a "mappings file".

The conditions file is a user-defined text file that uses the Render Toolbox 3 [[Conditions File Format]].  It contains variables and values which can modify the scene or affect how the scene is rendered.  It also determines how many times to render the scene.

The mappings file is a user-defined text file that uses the Render Toolbox 3 [[Mappings File Format]].  It specifies how to take variables from the conditions file and apply them to the scene file.  For example, a variable named "surfaceColor" could be applied to a material, and a variable named "lightColor" could be applied to a light source.

#### Rendering
Render Toolbox 3 can use two different physically-based renderers: [PBRT](http://pbrt.org/) and [Mitsuba](http://www.mitsuba-renderer.org/).  Both are open-source.  After batch processing, one renderer or both can render the scene to produce an image.

Render Toolbox 3 works with sampled spectra, as opposed to RGB colors.  This requires special multi-spectral builds of the renderers.  You can find pre-built renderers on the [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads) page, or instructions for [[Building Renderers]] here on the wiki.

The output of either renderer will be multi-spectral image files, which are difficult to visualize.  RenderToolbox includes tools for converting multi-spectral images to XYZ and sRBG color.  Many of these are borrowed from the [Psychophysics Toolbox](http://psychtoolbox.org/HomePage).

Render Toolbox 3 also has tools for combining multiple multi-spectral images into a single montage.

## Example: ColorChecker Dragons
A montage of 24 ["Color Checker"](http://www.babelcolor.com/main_level/ColorChecker.htm) dragons represents the typical Render Toolbox 3 workflow:
* **Modeling** The scene was modeled in Blender and saved in a Collada file, which included a camera, lights, a floor, walls, and a 3D dragon model.
* **Batch Processing** A conditions file specified 24 "Color Checker" colors.  A mappings file associated the colors with the dragon's surface material.  The batch renderer copied and modified the scene file 24 times, once for each color.
* **Rendering** Each renderer produced 24 multi-spectral images, one for each color.  Each batch of 24 was combined into a single sRGB montage.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

Above, the dragon scene was rendered with the PBRT renderer, 24 times, with the dragon's color as a variable.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

Above, the dragon scene was rendered with the Mitsuba renderer, 24 times, with the dragon's color as a variable.

## Getting Started
You can find instructions for [[Installing Render Toolbox 3]] and [[Getting Started]] here on the wiki.