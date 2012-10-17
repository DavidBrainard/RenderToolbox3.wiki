Render Toolbox is a set of Matlab tools that facilitate 3D scene rendering.  It emphasizes re-rendering of a scene under multiple conditions.  It allows comparison of renderings by different physically-based renderers.

## Workflow
Makes more sense to follow a scene than to describe components cold.

Working with Render Toolbox involves 3D modeling, configuration and processing in Matlab, and rendering.

A typical Render Toolbox workflow would involve a 3D modeler, Maltab, and a physically-based renderer.  Along the way it would use several **applications** and file formats.

Blender
Matlab
PBRT
Mitsuba

Collada: scene
Text: mappings, conditions
OpenEXR: multispectral images
Matlab .mat: multispectral image data
Tiff: sRGB output

#### Matlab Pre-Processing
Render Toolbox can modify the modeled scene before rendering.  This pre-processing happens in Matlab, based on user-supplied text files: a `Conditions file` and a `Mappings File`.

The `conditions file` contains a

Text: mappings, conditions
