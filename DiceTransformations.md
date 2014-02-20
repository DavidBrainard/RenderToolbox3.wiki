DiceTransformations is a variant of the [[Dice]] example scene.  It applies spatial transformations to one of the dice objects in the scene to demonstrate how spatial transformations can interact.  In particular, spatial transformations exported from the modeler can interact with spatial transformations applied in the RenderToolbox3 [mappings file](Mappings File Format), perhaps unexpectedly.

#### Separate Transformations vs Combined 4x4 Matrix 
This example was motivated by a change in how Blender exports spatial transformations to Collada files.  Blender's old default behavior was to export separate translation, rotation, and scale transformations.  These were easy and intuitive to modify with the mappings file because values specified in the mappings file had the same effect as values typed into the Blender user interface.

Around Blender version 2.69, Blender's default behavior changed to export one combined 4x4 transformation matrix instead of separate translation, rotation and scale.  The net effect is the same for separate transformations or 4x4 matrix, but the 4x4 matrix is harder to modify in the with the mappings file because the combined matrix obscures and confuses the individual transformations.

One way to get the old behavior is to choose the "TransRotLoc"  Transformation Type in Blender's [Export Collada Operator Presets](http://wiki.blender.org/index.php/Doc:2.6/Manual/Data_System/Files/Import/COLLADA).  The Operator Presets are accessible from Blender's Export Collada dialog when choosing the output file name.

This option only works if you have Blender and you can re-export your own Blender project to Collada.  If you have another Collada file that you can't re-export, you might need to deal with 4x4 transformation matrices in your mappings file.  Read on!

http://wiki.blender.org/index.php/Doc:2.6/Manual/Data_System/Files/Import/COLLADA

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice - reference (Mitsuba).png]]

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice - firstTry (Mitsuba).png]]

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice - identity (Mitsuba).png]]

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dice/Dice - fromScratch (Mitsuba).png]]
