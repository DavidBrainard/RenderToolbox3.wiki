The MaterialSpherePortable recipe is a variation on the [[MaterialSphere Example Scene]] recipe.  It renders the scene in a way that separates scene file generation from rendering.  That way, scene files could be generated on one machine, then rendered on a different machine.  This might be useful if, for example, one machine is convenient to work with, while another machine is fast and powerful.

The complete recipe is located in the RenderToolbox3 repository at:
```
(path-to-RenderToolbox3)/ExampleScenes/MaterialSphere/
```

#### Files
Like MaterialSphere, MaterialSpherePortable uses 4 basic files:
* `MaterialSphere.dae` is the Collada parent scene file, with camera, point light, sphere, and default material.
* `MakeMaterialSpherePortable.m` is the executive script that generates renderings and the final montage.
* `MaterialSphereBumpsMappings.txt` introduces custom materials and a bump map to the basic MaterialSphere scene.
* `MaterialSphereConditions.txt` lists 3 image names and 3 mappings groups, for the 3 renderings.

Most of these files behave the same way as they do in the original MaterialSphere scene.  Read below for how `MakeMaterialSpherePortable.m` separates scene file generation from rendering.  In particular, `MakeMaterialSpherePortable.m` must deal with auxiliary files like spectrum data spd-files and bitmap texture image files, that the 4 basic files refer to.

#### MakeMaterialSpherePortable.m
`MakeMaterialSpherePortable.m` is the executive script that binds together the Collada parent scene file, conditions file, and mappings file, and invokes RenderToolbox3 utilities to produce a family of renderer-native scene files and renderings.  Although all of these steps appear in one file, the scene file generation and rendering could be performed on separate machines.

Here is the full text, with comments:
```
%%% RenderToolbox3 Copyright (c) 2012-2013 The RenderToolbox3 Team.
%%% About Us://github.com/DavidBrainard/RenderToolbox3/wiki/About-Us
%%% RenderToolbox3 is released under the MIT License.  See LICENSE.txt.
%
%% Render the MaterialSphere scene in a portable fashion.

%% Choose example files, make sure they're on the Matlab path.
AddWorkingPath(mfilename('fullpath'));
parentSceneFile = 'MaterialSphere.dae';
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

% put output files in a subfolder named like this script
hints.outputSubfolder = mfilename();

%% Create scene files for Mistuba and PBRT.
%   this could happen on "machine A"
portableFolder = fullfile(GetOutputPath('tempFolder', hints), 'portable-scenes');
for renderer = {'Mitsuba', 'PBRT'}
    % choose one renderer
    hints.renderer = renderer{1};
    
    % save scene required files in a custom outFolder
    outFolder = fullfile(portableFolder, hints.renderer);
    scenes = MakeSceneFiles(parentSceneFile, conditionsFile, mappingsFile, hints, outFolder);
    
    % pack up scene descriptions in a mat file in the same outFolder
    scenePack = fullfile(outFolder, 'sceneDescriptions.mat');
    save(scenePack, 'scenes');
end

%% Render with Mitsuba and PBRT.
% this could happen on "machine B", after copying over the custom folder

% choose where to look for scenes from machineA
hints = GetDefaultHints();
hints.outputSubfolder = mfilename();
hints.isAbsoluteResourcePaths = false;
portableFolder = fullfile(GetOutputPath('tempFolder', hints), 'portable-scenes');

% how to convert multi-spectral images to sRGB
toneMapFactor = 100;
isScaleGamma = true;
originalFolder = pwd();
for renderer = {'Mitsuba', 'PBRT'}
    % choose one renderer
    hints.renderer = renderer{1};
    
    % unpack scene descriptions from the mat file
    sceneFolder = fullfile(portableFolder, hints.renderer);
    scenePack = fullfile(sceneFolder, 'sceneDescriptions.mat');
    scenePackData = load(scenePack);
    
    % render from the custom scene folder so renderers can find scene files
    cd(sceneFolder);
    radianceDataFiles = BatchRender(scenePackData.scenes, hints);
    
    % condense multi-spectral renderings into one sRGB montage
    montageName = sprintf('MaterialSpherePortable (%s)', hints.renderer);
    montageFile = [montageName '.png'];
    [SRGBMontage, XYZMontage] = ...
        MakeMontage(radianceDataFiles, montageFile, toneMapFactor, isScaleGamma, hints);
    
    % display the sRGB montage
    ShowXYZAndSRGB([], SRGBMontage, montageName);
end

cd(originalFolder);
```

Note the section labeled `Create scene files for Mistuba and PBRT`.  This code produces a family of 3 renderer-native scene files.  It copies these files to a custom folder called `outFolder`.  It also copies several auxiliary files to the same folder, such as geometry files created by the renderer ImportCollada functions, spectrum files that define sphere surface reflectances, and an image file used to create a bump map on the surface of the sphere.  These auxiliary files may be located anywhere on the Matlab path on the local machine, which we might call "machine A".  This section also creates a "pack" of scene file descriptions as returned from `MakeSceneFiles()`.

All of the scene and auxiliary files in the `outFolder` could be copied to a new machine, which we might call "machine B".

Machine B could execute the next section of code, labeled `Render with Mitsuba and PBRT`.  This code picks out the "pack" of scene descriptions saved in the specified `outFolder`, which would have been copied from "machine A".  These scene descriptions refer to the auxiliary geometry, spectrum, and image files that were copied in the same folder.  In order for the renderers to locate these files during rendering, the executive script changes directory to the copied `outFolder`.  It also sets `hints.isAbsoluteResourcePaths` to false  so that "machine B" can ignore any machine-specific file paths from "machine A".  That way, "machine B" could render the scene files and produce montages similar to the original [[MaterialSphere Example Scene]] montages.