RenderToolbox3 uses a "mappings file" to associate variables in a conditions file with parts of the scene. The mappings file should be a plain text file with mappings laid out in blocks.

#### Layout
A simple mappings file might look like this:
```
Collada {
    % swap camera handedness from Blender's Collada output
    Camera:scale = -1 1 1
}

Generic {
    % choose the dragon's material and color
    DragonMaterial-material:material:matte
    DragonMaterial-material:diffuseReflectance.spectrum = (dragonColor)
}
```
There are two mappings blocks, each begins with a name and is enclosed in `{}` braces.

The first block is named `Collada`.  Mappings inside this block will modify the Collada scene file.

The second block is named `Generic`.  Mappings inside this block will modify the scene after it's been converted to the native format for a renderer.  One of the mappings in this block uses `()` parentheses to refer to a conditions file variable named `dragonColor`.



This block can introduce scene elements that renderers know about, but Collada doesn't kn