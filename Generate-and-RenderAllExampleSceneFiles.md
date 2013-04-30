`GenerateAllExampleSceneFiles.m` and `RenderAllExampleSceneFiles.m` are templates for separating scene file generation from rendering, using existing scripts that don't "know about" the separation.

For example, most of the rendering scripts in the RenderToolbox3 `ExampleScenes/` folder don't attempt to separate scene file generation from rendering--they invoke `MakeSceneFiles()`, then immediately invoke `BatchRender()`.

Nevertheless, the two steps can be separated using global RenderToolbox3 preferences and invoking the rendering scripts twice: once to generate scene files and do a "dry run" instead of rendering, then a second time to reuse the generated scene files and actually render them.

Separating scene file generation from rendering can be useful, even when both steps occur on the same system.  For example, on some computing clusters, computation "worker" nodes are unable to generate Mitsuba scene files because they don't have access to OpenGL.  To make use of such clusters, scene files must be generated from a special node that has OpenGL.  Then the generated scene files can be rendered using multiple worker nodes.

`GenerateAllExampleSceneFiles.m` and `RenderAllExampleSceneFiles.m` are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/
```

#### GenerateAllExampleSceneFiles
`GenerateAllExampleSceneFiles.m` is a template for generating scene files, but not rendering them, using existing scripts.  The scene files will be created in the RenderToolbox3 "temp" folder, which can be specified with `setpref('RenderToolbox3', 'tempFolder', myTempFolder)`, or with a `hints` struct passed to the `MakeSceneFiles()` function.

By default, `GenerateAllExampleSceneFiles.m` invokes a list of example scene rendering scripts located in the RenderToolbox3 `ExampleScenes` subfolder.  It would be possible to invoke any custom rendering scripts, instead.

Here is the full text, with comments:
```
% Generate scene files for all example scenes, but don't render them.
%
% @details
% This script is useful for generating lots and lots of scene files, to be
% rendererd later with RenderAllExampleScenes().  In some production
% settings, like computer clusters, it's useful to have a top-level script
% that takes no arguments, like this one.  You should edit parameter values
% in this script to agree with your system.
%
% @details
% For Mitsuba scene files, this script must be run from a machine that has
% OpenGL support.  This might not be the case for computer cluster worker
% nodes.
%

clear;
clc;

%% Choose global RenderToolbox3 behavior.
setpref('RenderToolbox3', 'isParallel', false);
setpref('RenderToolbox3', 'isDryRun', true);
setpref('RenderToolbox3', 'isReuseSceneFiles', false);
setpref('RenderToolbox3', 'isPlot', false);

%% Invoke rendering scripts.
outputRoot = '/Users/ben/epic-scene-test';
makeFunctions = { ...
    'MakeCheckerboard.m', ...
    'MakeCoordinatesTest.m', ...
    'MakeCubanSphere.m', ...
    'MakeCubanSphereTextured.m', ...
    'MakeDice.m', ...
    'MakeDragon.m', ...
    'MakeDragonColorChecker.m', ...
    'MakeDragonGraded.m', ...
    'MakeDragonMaterials.m', ...
    'MakeInterior.m', ...
    'MakeInteriorDragon.m', ...
    'MakeInterreflection.m', ...
    'MakeMaterialSphere.m', ...
    'MakeRadianceTest.m', ...
    'MakeScalingTest.m', ...
    'MakeSimpleSphere.m', ...
    'MakeSimpleSquare.m', ...
    'MakeSpectralIllusion.m', ...
    'MakeTableSphere.m'};
results = TestAllExampleScenes(outputRoot, makeFunctions);
```
The first section is critical, labeled `Choose global RenderToolbox3 behavior`.  This chooses several RenderToolbox3 global preferences that affect the behavior of RenderToolbox3 functions:
 * setting `isParallel` to `false` ensures that RenderToolbox3 will generate scene files using the local machine, using "for" loops, and not distributed computing "parfor" loops.
 * setting `isDryRun` to `true` ensures that RenderToolbox3 will not attempt to render any scenes, even when rendering scripts invoke `BatchRender()`.
 * setting `isReuseSceneFiles` to `false` ensures that `MakeSceneFiles()` will create fresh scene files, instead of reusing existing files in the expected locations, with expected names.
 *  setting `isPlot` to `false` ensures that RenderToolbox3 plotting functions won't try to plot any data.  This is useful because `isDryRun` is set to to `true`, so renderings will not be available for plotting.  Custom rendering scripts can check the value `getpref('RenderToolbox3', 'isDryRun')` in order to avoid invoking other plotting functions.

The second section, labeled `Invoke rendering scripts`, can invoke any custom rendering commands.  By default, `GenerateAllExampleSceneFiles.m` chooses a list of example scene rendering scripts and passes them to the `TestAllExampleScenes()` function.  But all of the code in this section could be replaced with custom rendering commands.  It is not necessary to use existing example scene rendering scripts, nor is it necessary to use the `TestAllExampleScenes()` function.  The code in this section should match the corresponding section of `RenderAllExampleSceneFiles.m`.

#### RenderAllExampleSceneFiles
`RenderAllExampleSceneFiles.m` is a template for reusing existing scene files and rendering them, using existing scripts.  The scene files must be located in the RenderToolbox3 "temp" folder, which can be specified with `setpref('RenderToolbox3', 'tempFolder', myTempFolder)`, or with a `hints` struct passed to the `BatchRender()` function.

By default, `RenderAllExampleSceneFiles.m` invokes a list of example scene rendering scripts located in the RenderToolbox3 `ExampleScenes` subfolder.  It would be possible to invoke any custom rendering scripts, instead.

Here is the full text, with comments:
```
% Render example scene files that were generated previously.
%
% @details
% This script is useful for rendering lots and lots of scene files that
% were generated previously with GenerateAllExampleSceneFiles.  In some
% production settings, like  computer clusters, it's useful to have a
% top-level script that takes no arguments, like this one.  You should edit
% parameter values in this script to agree with your system.
%
% @details
% It should be possible to run this script from any machine, including one
% that does not have OpenGL support, or one that delegates to worker nodes
% that don't have OpenGL support.
%

clear;
clc;

%% Choose global RenderToolbox3 behavior.
setpref('RenderToolbox3', 'isParallel', true);
setpref('RenderToolbox3', 'isDryRun', false);
setpref('RenderToolbox3', 'isReuseSceneFiles', true);
setpref('RenderToolbox3', 'isPlot', false);

%% Invoke rendering scripts.
outputRoot = '/Users/ben/epic-scene-test';
makeFunctions = { ...
    'MakeCheckerboard.m', ...
    'MakeCoordinatesTest.m', ...
    'MakeCubanSphere.m', ...
    'MakeCubanSphereTextured.m', ...
    'MakeDice.m', ...
    'MakeDragon.m', ...
    'MakeDragonColorChecker.m', ...
    'MakeDragonGraded.m', ...
    'MakeDragonMaterials.m', ...
    'MakeInterior.m', ...
    'MakeInteriorDragon.m', ...
    'MakeInterreflection.m', ...
    'MakeMaterialSphere.m', ...
    'MakeRadianceTest.m', ...
    'MakeScalingTest.m', ...
    'MakeSimpleSphere.m', ...
    'MakeSimpleSquare.m', ...
    'MakeSpectralIllusion.m', ...
    'MakeTableSphere.m'};
results = TestAllExampleScenes(outputRoot, makeFunctions);
```
The first section is critical, labeled `Choose global RenderToolbox3 behavior`.  This chooses several RenderToolbox3 global preferences that affect the behavior of RenderToolbox3 functions:
 * setting `isParallel` to `true` allows RenderToolbox3 to use distributed computing "parfor" loops and delegate rendering jobs to a pool of Matlab instances.
 * setting `isDryRun` to `false` ensures that RenderToolbox3 actually render scenes whenever rendering scripts invoke `BatchRender()`.
 * setting `isReuseSceneFiles` to `true` allows `MakeSceneFiles()` to check for scene files that were created earlier, in the expected `tempFolder`, with the expected names.
 *  setting `isPlot` to `false` ensures that RenderToolbox3 plotting functions won't try to plot any data.  This is useful because "worker" Matlab instances might not have the ability to create plots, and might produce errors.  Custom rendering scripts can check the value `getpref('RenderToolbox3', 'isDryRun')` in order to avoid invoking other plotting functions.

The second section, labeled `Invoke rendering scripts`, can invoke any custom rendering commands.  By default, `RenderAllExampleSceneFiles.m` chooses a list of example scene rendering scripts and passes them to the `TestAllExampleScenes()` function.  But all of the code in this section could be replaced with custom rendering commands.  It is not necessary to use existing example scene rendering scripts, nor is it necessary to use the `TestAllExampleScenes()` function.  The code in this section should match the corresponding section of `GenerateAllExampleSceneFiles.m`.