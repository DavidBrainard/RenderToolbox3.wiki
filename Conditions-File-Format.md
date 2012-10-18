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

A few variable names are reserved for special RenderToolbox3 behaviors:
* `sceneFile` specifies a scene file to render
* `renderer` specifies which renderer should render the scene ("PBRT" or "Mitsuba").
* `imageName` specifies a base name for the output image (default is numbered images).
* `mappingsFile` specifies a mappings file, which associates variables with parts of the scene
* `adjustmentsFile` specifies an adjustmentsFile, which specifies scene elements that Collada doesn't know about
All of these special variables are optional.  All of them besides `imageName` can be specified in other ways.  When a variable is specified more than once, the value in the conditions file takes precedence.

A typical conditions file would mix arbitrary variables with special variables:
```
imageName     sceneFile          foo   bar   mySpectrum
% night time
nightCafe     myCafeScene.dae    1     0     moonLight.spd
nightPark     myParkScene.dae    0     1     moonLight.spd
nightHarbor   myHarborScene.dae  1     0     moonLight.spd
% dat time
dayCafe       myCafeScene.dae    1     0     dayLight.spd
dayPark       myParkScene.dae    0     1     dayLight.spd
dayHarbor     myHarborScene.dae  1     0     dayLight.spd
```