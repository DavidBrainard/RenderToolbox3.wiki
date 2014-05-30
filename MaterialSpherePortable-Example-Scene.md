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
%% Choose inputs for a new recipe.
% replace this config script with your own config script
configScript = 'RenderToolbox3ConfigurationTemplate';

% choose the 3D model and parameteric variations
parentSceneFile = 'MaterialSphere.dae';
conditionsFile = 'MaterialSphereConditions.txt';
mappingsFile = 'MaterialSphereBumpsMappings.txt';

% choose the order of operations for rendering the recipe
executive = { ...
    @MakeRecipeSceneFiles, ...
    @MakeRecipeRenderings, ...
    @MakeRecipeMontage, ...
    };

%% Choose RenderToolbox3 options.
% which materials to use, [] means all
hints.whichConditions = [];

% pixel size of each rendering
hints.imageWidth = 200;
hints.imageHeight = 160;

% put output files in a subfolder named like this script
hints.recipeName = 'MakeMaterialSpherePortable';
ChangeToWorkingFolder(hints);

% choose the renderer
hints.renderer = 'PBRT';

%% Make a new recipe that contains all of the above choices.
recipe = NewRecipe(configScript, executive, parentSceneFile, ...
    conditionsFile, mappingsFile, hints);

% add a log message about creating this new recipe
recipe = AppendRecipeLog(recipe, 'Portable recipe for Material Sphere');

%% Generate scene files and pack up the recipe.
% generate all the scene files for the recipe
recipe = ExecuteRecipe(recipe, 1);

% pack up the recipe with its pre-generated scene files
%   don't pack up boring temp files
archiveName = fullfile(GetUserFolder(), 'MaterialSpherePortable.zip');
PackUpRecipe(recipe, archiveName, {'temp'});

% boldly delete the recipe working folder now that it's packed up
scenesFolder = GetWorkingFolder('', false, hints);
rmdir(scenesFolder, 's');


%% Un-pack and render in a new location -- could be on another computer.
% locate the packed-up recipe
% change this archiveName if you moved to another computer
archiveName = fullfile(GetUserFolder(), 'MaterialSpherePortable.zip');

% choose a folder to un-pack the recipe into
% this could also be on another computer
newFolder = fullfile(GetUserFolder(), 'AnotherComputer');
hints.workingFolder = newFolder;

% un-pack the recipe into the new folder
recipe = UnpackRecipe(archiveName, hints);

% change the recipe's configureScript if you moved to a new machine.
configureScript = 'RenderToolbox3ConfigurationTemplate';
recipe.input.configureScript = configureScript;

% render the recipe from pre-generated scene files
recipe = ExecuteRecipe(recipe);
```

Note the section labeled `Create scene files for Mistuba and PBRT`.  This code produces a family of 3 renderer-native scene files.  It copies these files to a custom folder called `outFolder`.  It also copies several auxiliary files to the same folder, such as geometry files created by the renderer ImportCollada functions, spectrum files that define sphere surface reflectances, and an image file used to create a bump map on the surface of the sphere.  These auxiliary files may be located anywhere on the Matlab path on the local machine, which we might call "machine A".  This section also creates a "pack" of scene file descriptions as returned from `MakeSceneFiles()`.

All of the scene and auxiliary files in the `outFolder` could be copied to a new machine, which we might call "machine B".

Machine B could execute the next section of code, labeled `Render with Mitsuba and PBRT`.  This code picks out the "pack" of scene descriptions saved in the specified `outFolder`, which would have been copied from "machine A".  These scene descriptions refer to the auxiliary geometry, spectrum, and image files that were copied in the same folder.  In order for the renderers to locate these files during rendering, the executive script changes directory to the copied `outFolder`.  It also sets `hints.isAbsoluteResourcePaths` to false  so that "machine B" can ignore any machine-specific file paths from "machine A".  That way, "machine B" could render the scene files and produce montages similar to the original [[MaterialSphere Example Scene]] montages.