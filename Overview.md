Render Toolbox is a set of Matlab tools that facilitate 3D scene rendering with physically-based renderers.  It also supports batch-rendering of the same scene multiple times, with variables changing each time.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonMaterials%20%28PBRT%29.png]]

This dragon scene was rendered with the PBRT renderer, 4 times, with the dragon's material as a variable.

## Workflow
A typical Render Toolbox workflow starts with scene modeling, continues with batch processing of the scene model, and finishes with rendering of the scene to produce images.  This requires a few different applications and files.

#### Modeling
Most scenes start life in a 3D modeling application, which allows the user to define a 3D scene which contains shapes, materials, lights, and a camera.  The modeling application also lets the user save their scene to a file.

Render Toolbox uses [Collada](https://collada.org/mediawiki/index.php/COLLADA) scene files.  Collada is an XML-based, open standard for specifying 3D models.

So far, we have tested Render Toolbox with the open-source 3D modeler [Blender](http://www.blender.org/).  Blender produces Collada output that Render Toolbox likes.  Other modelers might work, too, but we have not tested their Collada output.

#### Batch Processing
Render Toolbox has a "batch renderer", which is a set of [Matlab](http://www.mathworks.com/products/matlab/) functions copy and modify a scene file before passing it on to a renderer.  The inputs to the batch renderer are the Collada scene file, a "conditions file", and a "mappings file".

The conditions file is a user-defined text file that uses the Render Toolbox 3 [[Conditions File Format]].  It contains a table with variable names and values.  Each column of text defines a variable which can modify a part of the 3D scene or affect how the scene should be rendered.  Each row of text contain a value for each variable.  The number of rows determines how many times the scene should be rendered.

The mappings file is a user-defined text file that uses the Render Toolbox 3 [[Mappings File Format]].  It specifies how to take variables from the conditions file and apply them to the scene file.  For example, a variable named "surfaceColor" could be applied to a material, and a variable named "lightColor" could be applied to a light source.

The mappings file uses custom syntax which is closely related to the structure of XML scene files.

#### Rendering
Render Toolbox knows how to work with two different physically-based renderers: [PBRT](http://pbrt.org/) and [Mitsuba](http://www.mitsuba-renderer.org/).  Both are open-source.  After batch processing, one renderer or both can render the scene to produce an image.

Render Toolbox expects to work with well-sampled spectra, as opposed to RGB colors.  Users can find pre-built, multi-spectral versions of either renderer at the [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads) page, or instructions for [[Building Renderers]] here on the wiki.

The output of either renderer will be multi-spectral image files, which are difficult to visualize.  RenderToolbox borrows tools from the [Psychophysics Toolbox](http://psychtoolbox.org/HomePage), and includes some new ones, for converting multi-spectral images to XYZ and sRBG color.

Render Toolbox also has tools for combining images from multiple conditions into a single montage.

## Example: ColorChecker Dragons
Here are two images which represent all of the above workflow.  The scene was modeled in Blender and saved in a Collada file, which included a camera, lights, a floor, walls, and a 3D dragon model.  A conditions file specified 24 ["Color Checker"](http://www.babelcolor.com/main_level/ColorChecker.htm) colors.  A mappings file associated the colors with the dragon's surface material.  The batch renderer copied and modified the scene 24 times, once for each color, and passed the modified scene to a renderer.  The 24 multi-spectral images were combined into a single montage, and converted to an sRGB image.  Each renderer produced its own montage.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]
This dragon scene was rendered with the PBRT renderer, 24 times, with the dragon's color as a variable.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]
This dragon scene was rendered with the Mitsuba renderer, 24 times, with the dragon's color as a variable.

## Getting Started
You can find instructions for [[Installing Render Toolbox 3]] and [[Getting Started]] here on the wiki.