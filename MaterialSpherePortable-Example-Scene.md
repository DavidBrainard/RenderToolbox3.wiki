The MaterialSpherePortable example scene is a variation on the [[MaterialSphere Example Scene]].  It renders the scene in a way that separates scene file generation from rendering.  That way, scene files could be generated on one machine, and rendered on another.

This wiki page assumes you are already somewhat familiar with Blender.  See [[Getting Started]] for some Blender basics.

The scene file and example code are located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/MaterialSphere/
```

#### Files
Like MaterialSphere, MaterialSpherePortable uses 4 basic files:
* `MaterialSphere.dae` is the Collada scene file, with camera, point light, sphere, and default material.
* `MakeMaterialSpherePortable.m` is the Matlab script that generates renderings and the final montage.
* `MaterialSphereBumpsMappings.txt` introduces bump maps to the basic MaterialSphere scene.
* `MaterialSphereConditions.txt` lists 3 image names and 3 mappings groups, for the 3 renderings.

Most of these files behave the same way as they do in the original MaterialSphere scene.  Read below for how `MakeMaterialSpherePortable.m` separates scene file generation from rendering.  In particular, `MakeMaterialSpherePortable.m` must deal with auxiliary files like spectrum definitions and image files, that the 4 basic files refer to.

#### MakeMaterialSpherePortable.m
`MakeMaterialSpherePortable.m` is the top-level Matlab script that renders the scene.  It chooses input and output files, sets renderer options, generates scene files, and invokes PBRT and Mitsuba.  Although all of these steps occur in one file, the scene file generation and rendering could be performed on separate machines.

Here is the full text, with comments:
```
%% Render the MaterialSphere scene in a portable fashion.
clear;
clc;

%% Choose example files, make sure they're on the Matlab path.
AddWorkingPath(mfilename('fullpath'));
sceneFile = 'MaterialSphere.dae';
conditionsFile = 'MaterialSphereConditions.txt';
mappingsFile = 'MaterialSphereBumpsMappings.txt';

%% Choose batch renderer options.
% which materials to use, [] means all
hints.whichConditions = [];

% pixel size of each rendering
hints.imageWidth = 200;
hints.imageHeight = 160;

% resources like images and spectrum files should use relative paths
hints.isAbsoluteResourcePaths = false;

%% Create scene files for Mistuba and PBRT.
%   this coould happen on "machine A"
startFolder = pwd();
for renderer = {'Mitsuba', 'PBRT'}
    % choose one renderer
    hints.renderer = renderer{1};
    
    % save scene files and auxiliary files in a custom folder
    outFolder = fullfile(startFolder, 'portable-scenes', hints.renderer);
    MakeSceneFiles(sceneFile, conditionsFile, mappingsFile, hints, outFolder);
end

%% Render with Mitsuba and PBRT.
% this could happen on "machine B", after copying over the custom folder

% how to convert multi-spectral images to sRGB
toneMapFactor = 100;
isScaleGamma = true;
for renderer = {'Mitsuba', 'PBRT'}
    % choose one renderer
    hints.renderer = renderer{1};
    
    % locate scene ".xml" files in the custom folder
    sceneFolder = fullfile(startFolder, 'portable-scenes', hints.renderer);
    sceneFiles = FindFiles(sceneFolder, '\.xml');
    
    % render from the custom folder so renderers can find auxiliary files
    cd(sceneFolder);    
    outFiles = BatchRender(sceneFiles, hints);
    
    % condense multi-spectral renderings into one sRGB montage
    montageName = sprintf('MaterialSpherePortable (%s)', hints.renderer);
    montageFile = [montageName '.png'];
    [SRGBMontage, XYZMontage] = ...
        MakeMontage(outFiles, montageFile, toneMapFactor, isScaleGamma, hints);
    
    % display the sRGB montage
    ShowXYZAndSRGB([], SRGBMontage, montageName);
end

cd(startFolder);
```
TODO: more explanation of auxiliary files.
