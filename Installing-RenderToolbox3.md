RenderToolbox3 runs in [Matlab](http://www.mathworks.com/products/matlab/).  From Matlab, it calls on other libraries and applications.  Installing RenderToolbox3 involves downloading the RenderToolbox3 Matlab code, installing the required libraries and applications, and configuring the Matlab path and preferences.

Depending on your platform, you might also need to compile some things.  If you use OS X 10.6 or later, you should be able all set.

#### RenderToolbox3 Matlab Code
GitHub static zip or git clone.
remember where

#### Required Libraries and Applications.
PBRT and Mitsuba.  For OS X 10.6 or later, see [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads).  Otherwise, see [[Building Renderers]].
remember where PBRT
remember where Mitsuba

OpenEXR

Psychophysics toolbox

#### Configuring Matlab
InitializeRenderToolbox(true)

setpref('PBRT', 'app')
setpref('Mitsuba', 'executable')

#### Building Mex Functions
ReadMultichannelEXR()