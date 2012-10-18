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
Any line that begins with a `%` character is ignored as a comment.  For example:
```
Collada {
    % on second thought, don't swap camera handedness
    %Camera:scale = -1 1 1
}
```

#### Block Names
Block names determine how RenderToolbox3 interprets mappings and applies them to the scene.  There are 4 valid block names:
* `Collada` mappings modify the Collada scene file.  This is the first step in batch processing.
* `PBRT` mappings modify the the PBRT scene adjustments file.
* `Mitsuba` mappings modify the the Mitsuba scene adjustments file.
* `Generic` mappings modify the scene adjustments file for either renderer.  Only a few generic scene elements are defined in RenderToolbox3.
Blocks with any other name will not be used.

'PBRT', 'Mitsuba', and 'Generic' blocks can introduce scene elements that Collada doesn't know about, but renderers do know about.  This includes sampled spectra.  These mappings operate on the [[Adjustments File]] for the chosen renderer.

#### Block Groups

#### Collada Mappings

#### Generic Mappings

#### PBRT and Mitsuba Mappings