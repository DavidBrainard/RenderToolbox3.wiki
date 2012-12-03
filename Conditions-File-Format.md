RenderToolbox3 uses a "conditions file" to organize variables used by the batch renderer.  Some variables control the rendering process and these use special keyword names.  Other variables are user-defined and have arbitrary names.  Every variable gets a list of values, and the number of values determines how many variants of the scene should be rendered.

#### Layout
The conditions file should be a plain text file with variables laid out in rows and columns.

A typical conditions file would look like this:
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

Subsequent rows contains one value per variable.  In this example, each variable has 6 values, representing 6 scene variants to be rendered.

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

#### Keyword Variables
Variables with keyword names affect the RenderToolbox3 batch rendering process:
* `sceneFile` specifies the scene to render for each condition.
* `renderer` specifies which renderer should render the scene ("PBRT" or "Mitsuba").
* `adjustmentsFile` specifies a renderer adjustmentsFile, which includes scene elements that Collada doesn't know about.
* `imageName` specifies a base name for the output image (default is numbered images).
* `imageHeight` specifies the height in pixels of the output image
* `imageWidth` specifies the width in pixels of the output image
* `mappingsFile` specifies a mappings file, which associates variables with parts of the scene.
* `groupName` specifies which blocks of mappings to use from the mappings file.

All of the keyword variables are optional.  All of them besides `imageName` and `groupName` can be specified by other means when invoking the batch renderer.  When a variable is specified more than once, the value in the conditions file takes precedence.

See [[Adjustments Files]] for more about adjustments files.  See [[Mappings File Format]] for more about mappings files.

#### User-Defined Variables
User-defined variables can have arbitrary names.  It's probably a good idea if they contain only alphanumeric characters.