The Dragon example scene contains a dragon model in the corner of a room, illuminated with 3 directional lights.  The ColorChecker version of the scene uses 24 sampled spectra to render the dragon in 24 colors.  The final 4x6 montage of 24 dragons resembles a standard ["Color Checker"](http://www.babelcolor.com/main_level/ColorChecker.htm) chart.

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

Here is the full text of `MakeDragonColorChecker.m`:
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
hints.whichConditions = [];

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
    
    % make 24 multispectral renderings, saved in .mat files
    outFiles = BatchRender(sceneFile, conditionsFile, mappingsFile, hints);
    
    % condense multispectral renderings into one sRGB montage, 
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

#### DragonColorCheckerConditions.txt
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