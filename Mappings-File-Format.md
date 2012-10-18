RenderToolbox3 uses a "mappings file" to associate variables in a conditions file with parts of the scene. The mappings file should be a plain text file with mappings laid out in blocks.

## Layout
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

Mappings in a block with any other name will go unused.

'PBRT', 'Mitsuba', and 'Generic' blocks can introduce scene elements that Collada doesn't know about, but renderers do know about.  This includes sampled spectra.  These mappings operate on the [[Adjustments File]] for the chosen renderer.

#### Block Groups
Blocks can belong to named groups.  Group names allow related blocks to be selected, and other blocks to be ignored.  The group name must follow the block name:
```
PBRT plasticGroup {
    % specify PBRT-style plastic material stuff
}
Mitsuba plasticGroup {
    % specify Mitsuba-style plastic material stuff
}
PBRT metalGroup {
    % specify PBRT-style metal material stuff
}
Mitsuba metalGroup {
    % specify Mitsuba-style material stuff
}
```
Here there are 2 pairs of blocks: one pair uses the group name `plasticGroup` and the other uses the name `metalGroup`.

The 4 blocks could be switched on and off in pairs, with a conditions file that specifies a `groupName` variable:
```
groupName    foo   bar
metalGroup   0     1
metalGroup   1     1
```
See [[Conditions File Format]] for more about conditions files.

Blocks with no group name are always used.  If the conditions file does not specify a `groupName` variable, all blocks are used.

## Mappings
A "mapping" assigns a value to part of the scene.  Mappings generally have the form
`left-hand-target` `operator` `right-hand-value`.
There are a few variations on this form, to be used in blocks with different names.

#### Parentheticals
The `left-hand-target` and `right-hand-value` may contain named variables enclosed in `()` parentheses.  If a conditions file specifies a variable with the same name, the parenthetical will be replaced with a variable value.  The mappings file is reused this way, once per condition.

For example, consider a mapping with a parenthetical for the variable `dragonColor`:
`DragonMaterial-material:diffuseReflectance.spectrum` `=` `(dragonColor)`

Also consider a conditions file with a variable named `dragonColor`:
```
dragonColor
red.spd
gold.spd
orange.spd
```
The conditions file specifies 3 values for `dragonColor`.  The scene would be rendered 3 times, and each time a different value would be substituted for the parenthetical text `(dragonColor)`.

#### `right-hand-value`
[scene DOM path]
<scene DOM path>
constant

#### `operator`
=
+=
-=
*=
/=

#### Collada Mappings
<scene DOM paths>
generic syntax

#### PBRT and Mitsuba Mappings
<scene DOM paths>
generic syntax
generic elements

#### Generic Mappings
<scene DOM paths>
generic syntax
generic elements