RenderToolbox3 uses a "conditions file" to organize variables used during batch processing.  Some variables control the rendering process and use special keyword names.  Other variables are user-defined and have arbitrary names.  Every variable has several values, and the number of values determines how many variants of the scene should be rendered.

#### Layout
The conditions file should be a plain text file with variables laid out in rows and columns.  A typical conditions file might look like this:
```
imageName     sceneFile          foo   bar   myLightingSpectrum
% night time
nightCafe     myCafeScene.dae    1     0     moonLight.spd
nightPark     myParkScene.dae    0     1     moonLight.spd
nightHarbor   myHarborScene.dae  1     0     moonLight.spd
% day time
dayCafe       myCafeScene.dae    1     0     dayLight.spd
dayPark       myParkScene.dae    0     1     dayLight.spd
dayHarbor     myHarborScene.dae  1     0     dayLight.spd
```
The first row contains variable names: `imageName` and `sceneFile` are keywords that would control the rendering process.  `foo`, `bar`, and `myLightingSpectrum` represent user-defined variables.

Subsequent rows contains one value per variable.  In this example, each variable has 6 values, representing 6 scene variants.

Rows must be separated by newlines, and columns must be separated by tabs.

#### Comments
Any line that begins with a `%` character is ignored as a comment (except the first line).  For example:
```
imageName     sceneFile          foo   bar   myLightingSpectrum
% night time
nightCafe     myCafeScene.dae    1     0     moonLight.spd
nightPark     myParkScene.dae    0     1     moonLight.spd
% the harbor scene file is broken
%nightHarbor   myHarborScene.dae  1     0     moonLight.spd
```

#### Variable Names
Variables can have arbitrary names.  It's probably a good idea if they contain only alphanumeric characters.  

A few special variables affect the RenderToolbox3 batch rendering process:
* `sceneFile` specifies the scene to render for each condition.
* `renderer` specifies which renderer should render the scene ("PBRT" or "Mitsuba").
* `adjustmentsFile` specifies a renderer adjustmentsFile, which includes scene elements that Collada doesn't know about.
* `imageName` specifies a base name for the output image (default is numbered images).
* `mappingsFile` specifies a mappings file, which associates variables with parts of the scene.
* `groupName` specifies which blocks of mappings to use from the mappings file.
All of these special variables are optional.

All of them besides `imageName` and 'groupName' can be specified by other means when invoking the batch renderer.  When a variable is specified more than once, the value in the conditions file takes precedence.

See [[Adjustments Files]] for more about adjustments files.  See [[Mappings File Format]] for more about mappings files.

A typical conditions file would mix arbitrary variables with special variables:
```
imageName     sceneFile          foo   bar   myLightingSpectrum
% night time
nightCafe     myCafeScene.dae    1     0     moonLight.spd
nightPark     myParkScene.dae    0     1     moonLight.spd
nightHarbor   myHarborScene.dae  1     0     moonLight.spd
% day time
dayCafe       myCafeScene.dae    1     0     dayLight.spd
dayPark       myParkScene.dae    0     1     dayLight.spd
dayHarbor     myHarborScene.dae  1     0     dayLight.spd
```
In this example, 3 different scenes would be rendered: a cafe, a park, and a harbor.  Each one would be rendered twice, once with night time lighting, and once with day time lighting.  There would be 6 total renderings, and each output image would have a unique, intuitive name.  Note that Collada scene files usually use the `.dae` extension, and sampled spectrum files often use the `.spd` extension.