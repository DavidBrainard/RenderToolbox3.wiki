The Dice example scene shows 4 6-sided dice in mid-roll.  It uses a 6-sided die model made in Blender (version 2.63), and wraps the model in a texture defined in an OpenEXR image file.

This page outlines how the scene was created, and includes links to relevant Blender tutorials.  It should apply to other RenderToolbox3 scenes that use textures.  In particular, it shows how to define and export UV texture coordinates with Blender.

Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28PBRT%29.png]]

_Above, PBRT rendered the Dice scene with the direct-lighting integrator._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Dice scene with the direct-lighting integrator._

#### Modeling the Die (Blender)
The Dice scene began with a model of a 6-sided die, created by follo

This was a helpful video about making 1D6:
http://youtu.be/ssz9gcP0Ggg

This was also helpful in figuring out how to export subdivided geometry:
http://www.blender.org/forum/viewtopic.php?p=70226&sid=03e5b18ccdbba955ec7fda8e9359048d

#### Adding a Texture (Blender)
I believe Blender will export UV coordinates to Collada.  But I need to set it up in Blender.  I'm about half way through this video:
http://www.youtube.com/watch?v=NpkG6ygVals

Sometimes Blender's interface is confusing:
http://blenderartists.org/forum/showthread.php?220415-Attempting-to-UV-unwrap-but-nothing-shows-in-UV-view

#### Rendering with a Texture (RenderToolbox3)
The flow is a bit strange:
 - strip out the texture so that Mitsuba doesn't try anything on its own
 - re-add the texture in the mappings file
 - render

A mappings file excerpt:
```
% specify Mitsuba-style bitmap texture for the dice
Mitsuba {
    % define a texture that usues an .exr image
    diceTexture:texture:bitmap
    diceTexture:filename.string = DiceUVLayoutTest.exr

    % use the texture for the dice reflectance
    %   this requires a special Mitsuba Scene Dom path
    Textured-material:bsdf:diffuse
    <Textured-material:ref|name=reflectance.id> = diceTexture
}

% specify PBRT-style bitmap texture for the dice
PBRT {
    % define a texture that usues an .exr image
    diceTexture:Texture:spectrum
    diceTexture:class.string = imagemap
    diceTexture:filename.string = DiceUVLayoutTest.exr

    % use the texture for the dice reflectance
    Textured-material:Material:matte
    Textured-material:Kd.texture = diceTexture
}
```
