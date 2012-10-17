Render Toolbox is a set of Matlab tools that facilitate 3D scene rendering with physically-based renderers.  It also supports batch-rendering of the same scene multiple times, with variables changing each time.

## Workflow
A typical Render Toolbox workflow starts with scene modeling, continues with batch processing of the scene model, and finishes with rendering of the scene to produce images.  This requires a few different applications and files.

#### Modeling
Most scenes start life in a 3D modeling application, which allows the user to define a 3D scene which contains shapes, materials, lights, and a camera.  The modeling application also lets the user save their scene to a file.

Render Toolbox uses Collada scene files, which are XML-based and use an open standard for specifying 3D models.

So far, we have tested Render Toolbox with the open-source 3D modeler Blender.  Blender produces Collada output that Render Toolbox likes.  Other modelers might work, too, but we have not tested their Collada output.

#### Batch Processing
The Render Toolbox batch renderer is a set of Matlab functions that can read a Collada scene file, modify it, and pass it on to a renderer.  The inputs to the batch renderer are the Collada scene file, a "conditions file", and a "mappings file".

The conditions file is a user-defined text file which contains variable names and values.  Each variable can modify a part of the 3D scene or affect how the scene should be rendered.  The number of values for each variable determines how many times the scene should be rendered.

The mappings file specifies how to take variables from the conditions file and apply them to the scene file.  For example, a variable "color" could be applied to a 