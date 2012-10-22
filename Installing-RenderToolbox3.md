RenderToolbox3 runs in [Matlab](http://www.mathworks.com/products/matlab/).  From Matlab, it calls on other libraries and applications.  Installing RenderToolbox3 involves downloading the RenderToolbox3 Matlab code, installing the required libraries and applications, and configuring the Matlab path and preferences.

Depending on your platform, you might also need to compile some things.  If you use OS X 10.6 or later, you should be able all set.

#### RenderToolbox3 Matlab Code
https://github.com/DavidBrainard/RenderToolbox3
GitHub static zip or git clone.

http://git-scm.com/

remember where

#### Required Libraries and Applications.
PBRT and Mitsuba.  For OS X 10.6 or later, see [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads).  Otherwise, see [[Building Renderers]].
remember where PBRT
remember where Mitsuba

Psychophysics toolbox
http://www.psychtoolbox.org/PsychtoolboxDownload
or
https://github.com/kleinerm/Psychtoolbox-3

Don't worry about mex functions.  Specifically using the m-functions in
PsychCal
PsychColorimetric
PsychColorimetricData

remember where

Brainard Lab toolbox
https://platypus.psych.upenn.edu/repos/toolboxes/BrainardLabToolbox/trunk

remember where

#### Configuring Matlab
add to path with subfolders
RenderToolbox3 code
Psychophysics toolbox
Brainard Lab toolbox

InitializeRenderToolbox(true)
setpref('PBRT', 'app', 'path-to-pbrt-v2-spectral')
setpref('Mitsuba', 'executable', 'path-to-mitsuba')

#### Building Mex Functions
ReadMultichannelEXR()

OpenEXR
http://www.openexr.com/index.html
http://www.macports.org/index.php
