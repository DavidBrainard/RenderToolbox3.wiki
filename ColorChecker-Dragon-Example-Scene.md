The Dragon example scene contains a dragon model in the corner of a room, illuminated with 3 directional lights.  The ColorChecker version of the scene uses 24 sampled spectra to render the dragon in 24 colors.  The final 4x6 montage of 24 dragons resembles a standard ["Color Checker"](http://www.babelcolor.com/main_level/ColorChecker.htm) chart.

This wiki page assumes you are already somewhat familiar with Blender.  See [[Getting Started]] for some Blender basics.

The scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/Dragon/
```
Here is what the final montage looks like, as rendered with PBRT and Mitsuba:
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28PBRT%29.png]]

_Above, PBRT rendered the Dragon scene, 24 times, with the dragon's color as a variable._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/Dragon/DragonColorChecker%20%28Mitsuba%29.png]]

_Above, Mitsuba rendered the Dragon scene, 24 times, with the dragon's color as a variable._

#### Files
The ColorChecker Dragon uses 4 files:
* `Dragon.dae` is the Collada scene file with camera, lights, dragon, floor, walls, and default materials.
* `MakeDragonColorChecker.m` is the Matlab script that generates renderings and the final montage.
* `DragonColorCheckerMappings.txt` introduces new materials and sampled spectra to the scene.
* `DragonColorCheckerConditions.txt` lists 24 sampled spectra, for 24 the renderings.

Read more below, about how each file contributes to the final montage.

**Note**: the `Dragon/` folder contains other files as well, which can render the Dragon scene in different ways.

#### Dragon.dae
`Dragon.dae` is the Collada scene file that is the basis for the ColorChecker Dragon renderings and montage.  You can view the scene with a modeling application like Blender.

In Blender, try creating a new empty scene.  You might need to delete a few objects that Blender adds by default.  Then try clicking **File** -> **import** -> **COLLADA (.dae)**, and choosing `Dragon.dae`.  You should be able to explore the scene and each scene object.

#### MakeDragonColorChecker.m
`MakeDragonColorChecker.m` is the top-level Matlab script that renders the scene.  It chooses input and output files, sets renderer options, invokes PBRT and Mitsuba, and assembles multi-spectral renderings from each renderer into a final sRGB montage.

Here is the full text, with comments:
```
%% Render the Dragon scene with 24 ColorChecker colors.

clear;
clc;

%% Create new files in the same folder as these example files.
working = fullfile(RenderToolboxRoot(), 'ExampleScenes', 'Dragon');
cd(working);

%% Choose example files.
sceneFile = 'Dragon.dae';
conditionsFile = 'DragonColorCheckerConditions.txt';
mappingsFile = 'DragonColorCheckerMappings.txt';

%% Choose batch renderer options.

% which colors to use, [] means all 24
hints.whichConditions = 1:4;

% pixel size of each rendering
hints.imageWidth = 150;
hints.imageHeight = 120;

% automatically clean up batch renderer intermediate files?
hints.isDeleteIntermediates = true;

% put multi-spectral renderings in a subfolder
batchOutputs = fullfile(working, 'outputColorChecker');
hints.outputFolder = batchOutputs;

%% Render with Mitsuba and PBRT.

% how to convert multi-spectral images to sRGB
toneMapFactor = 100;
isScaleGamma = true;

% make a montage with each renderer
for renderer = {'Mitsuba', 'PBRT'}
    
    % choose one renderer
    hints.renderer = renderer{1};
    
    % make 24 multi-spectral renderings, saved in .mat files
    outFiles = BatchRender(sceneFile, conditionsFile, mappingsFile, hints);
    
    % condense multi-spectral renderings into one sRGB montage, 
    %   saved in a .tiff file
    montageName = sprintf('%s (%s)', 'DragonColorChecker', hints.renderer);
    montageFile = [montageName '.tiff'];
    [SRGBMontage, XYZMontage] = ...
        MakeMontage(outFiles, montageFile, toneMapFactor, isScaleGamma);
    
    % display the sRGB montage
    ShowXYZAndSRGB([], SRGBMontage, montageName);
end

% automatically clean up multi-spectral renderings?
if hints.isDeleteIntermediates
    rmdir(batchOutputs, 's')
end
```

#### DragonColorCheckerMappings.txt
`DragonColorCheckerMappings.txt` is the mappings file, which modifies the scene with things that Collada doesn't know about.

It swaps the handedness of the scene camera, so that Collada, PBRT, and Mitsuba cameras all agree.  It specifies matte material for the floor, walls, and dragon, replacing the default material from the Collada scene.  It specifies a sampled spectrum to use for each material's reflectance.  It also specifies a daylight sampled spectrum to use for each of the scene's 3 lights.

**Note**: some spectra are specified in `.spd` spectrum files.  These can be found in the RenderToolbox3 `RenderData/` subfolder.  Other spectra are specified as lists of wavelength:intensity pairs.  For example, `300:0.75 800:0.75` specifies that the intensity at 300nm and 800nm should be 0.75.

The parenthetical text `(dragonColor)` refers to the conditions file, below.  `dragonColor` is a variable that gets replaced with a different value for each rendering condition.  In this case, it gets replaced with a different sampled spectrum, for each of 24 different conditions.

Here is the full text, with comments:
```
Collada {
    % swap camera handedness from Blender's Collada output
    Camera:scale|sid=scale = -1 1 1
}

% specify generic scene elements that apply to PBRT and Mitsuba
Generic {
    % make gray walls and floor
    WallMaterial-material:material:matte
    WallMaterial-material:diffuseReflectance.spectrum = 300:0.75 800:0.75
    FloorMaterial-material:material:matte
    FloorMaterial-material:diffuseReflectance.spectrum = 300:0.5 800:0.5

    % make a color-changing, matte dragon!
    DragonMaterial-material:material:matte
    DragonMaterial-material:diffuseReflectance.spectrum = (dragonColor)

    % use a daylight spectrum for all 3 lights
    SunX-light:light:directional
    SunX-light:intensity.spectrum = D65.spd
    SunY-light:light:directional
    SunY-light:intensity.spectrum = D65.spd
    SunZ-light:light:directional
    SunZ-light:intensity.spectrum = D65.spd
}
```
**Note**: the names `Camera`, `WallMaterial-material`, `FloorMaterial-material`, `DragonMaterial-material`, `SunX-light`, `SunY-light`, and `SunZ-light` are the unique identifiers for elements of the scene.  These identifiers are used in the Collada scene file and the mappings file, and are the points of contact between the two files.

See [[Mappings File Format]], and [[Mappings Syntax]] for more about mappings and introducing new elements to the scene.

See [[Adjustments Files]] and [[Scene DOM Paths]] for more about scene element unique identifiers.

#### DragonColorCheckerConditions.txt
`DragonColorCheckerConditions.txt` is the conditions file, which lists variable names and values for each condition.

For the ColorChecker Dragon, it is just a list of 24 `.spd` spectrum files.  These are located in the `RenderData/` subfolder of RenderToolbox3.  Each file name replaces the `(dragonColor)` text in the mappings file, above.

Here is the full text:
```
dragonColor
mccBabel-1.spd
mccBabel-2.spd
mccBabel-3.spd
mccBabel-4.spd
mccBabel-5.spd
mccBabel-6.spd
mccBabel-7.spd
mccBabel-8.spd
mccBabel-9.spd
mccBabel-10.spd
mccBabel-11.spd
mccBabel-12.spd
mccBabel-13.spd
mccBabel-14.spd
mccBabel-15.spd
mccBabel-16.spd
mccBabel-17.spd
mccBabel-18.spd
mccBabel-19.spd
mccBabel-20.spd
mccBabel-21.spd
mccBabel-22.spd
mccBabel-23.spd
mccBabel-24.spd
```
See [[Conditions File Format]] for more about specifying variables and values.