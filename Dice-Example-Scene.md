The Dice example scene shows 4 6-sided dice in mid-roll.  It uses a 6-sided die model made in Blender (version 2.63), and wraps the model in a texture defined in an OpenEXR image file.

This page outlines how the scene was created, and includes links to relevant Blender tutorials.  It should be applicable to other RenderToolbox3 scenes that use textures.  In particular, it shows how to export correct UV texture coordinates from Blender.

Here is what the scene looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28PBRT%29.png]]

_Above, PBRT rendered the Dice scene with the direct-lighting integrator._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Dice scene with the direct-lighting integrator._

I believe Blender will export UV coordinates to Collada.  But I need to set it up in Blender.  I'm about half way through this video:
http://www.youtube.com/watch?v=NpkG6ygVals

This was also helpful:
http://blenderartists.org/forum/showthread.php?220415-Attempting-to-UV-unwrap-but-nothing-shows-in-UV-view

There is a box in blender that stretches cylindrical UV coordinates to fit the current image.  This helpful with CubanSphereTextures.  It turned out to be hard to stretch the image using renderer parameters because the image sometimes disappeared!  The box was in the left-hand panel during the "U" tool menu.

This was a helpful video about making 1D6:
http://youtu.be/ssz9gcP0Ggg

This was also helpful in figuring out how to export subdivided geometry:
http://www.blender.org/forum/viewtopic.php?p=70226&sid=03e5b18ccdbba955ec7fda8e9359048d

I combined all of the above when I made the Dice scene.  It came out pretty sweet, and with not much fuss!  It would make a good subject for a wiki page.
