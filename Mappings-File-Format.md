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
There are two mappings blocks, each begins with a name and is enclosed in `{}` braces.  The first block is named `Collada` and contains one mapping.  The second block is named `Generic` and contains two mappings.  Block names determine how RenderToolbox3 interprets each mapping.

#### Comments
Any line that begins with a `%` character is ignored as a comment (except the first line).  For example:
```
Collada {
    % don't swap camera handedness
    %Camera:scale = -1 1 1
}
```

This block can introduce scene elements that renderers know about, but Collada doesn't kn