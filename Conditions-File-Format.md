RenderToolbox3 uses a "conditions file" to organize variables used during batch processing.  The conditions file should be a plain text file with variables laid out in a table.

#### Layout
A simple conditions file might look like this:
```
foo   bar   mySpectrum
1     0     firstSpectrum.spd
3     1     secondSpectrum.spd
5     0     thirdSpectrum.spd
```
The first row contains three variable names: `foo`, `bar`, and `mySpectrum`.  Each subsequent row contains a value for each variable.  Rows must be separated by newlines, and columns must be separated by tabs.

#### Comments
Any line that begins with a `%` character is ignored as a comment (except the first line).  For example:
```
foo   bar   mySpectrum
1     0     firstSpectrum.spd
3     1     secondSpectrum.spd
% it doesn't work when foo=5
%5    0     thirdSpectrum.spd
7     1     fourthSpectrum.spd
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
All of these special variables are optional.  All of them besides `imageName` and 'groupName' can be specified by other means when invoking the batch renderer.  When a variable is specified more than once, the value in the conditions file takes precedence.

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