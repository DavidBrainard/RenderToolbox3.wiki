RenderToolbox3 runs in [Matlab](http://www.mathworks.com/products/matlab/).  From Matlab, it calls on other libraries and applications.  Installing RenderToolbox3 involves downloading the RenderToolbox3 Matlab code, installing the required applications and libraries, and configuring the Matlab path and preferences.

Depending on your platform, you might also need to compile some things.  If you use OS X 10.6 or later, you should be able all set.

#### RenderToolbox3 Matlab Code
You can get the RenderToolbox3 Matlab code from GitHub.  Here is a static [.zip archive](https://github.com/DavidBrainard/RenderToolbox3/zipball/master) of the code.

If you have the version control tool [Git](http://git-scm.com/), you can get the code and also keep it up to date.  Clone the repository here:
```
git@github.com:DavidBrainard/RenderToolbox3.git
```

Either way, remember where you put the code.  This is your `path-to-RenderToolbox3`.

#### Required Applications and Libraries.
#####Renderers
RenderToolbox3 uses the physically-based renderers PBRT and Mitsuba.  These are separate open-source projects, that do not run in Matlab.

If you're using OS X 10.6 or later, you can download pre-built versions of the renderers from the RenderToolbox3 [downloads](https://github.com/DavidBrainard/RenderToolbox3/downloads) page.

Otherwise, see [[Building Renderers]] for more about how to build the renderers from source.

Once you have the renderers, remember where you put them.  These will be your `path-to-PBRT` and `path-to-Mitsuba`

##### Psychophysics Toolbox
RenderToolbox3 uses a few functions from the [Psychophysics Toolbox](http://www.psychtoolbox.org/), aka Psychtoolbox.  You can download Psychtoolbox with the [official instructions](http://www.psychtoolbox.org/PsychtoolboxDownload), or from the Psychtoolbox [GitHub site](https://github.com/kleinerm/Psychtoolbox-3).

Psychtoolbox is a large project which includes several intricate Mex-functions.  These might not work with all platforms, and might be difficult to build.  Don't worry about these.  RenderToolbox3 only uses a few .m functions and .mat data files from Psychtoolbox.  These are located in the folders:
* `PsychCal/`
* `PsychColorimetric/`
* `PsychColorimetricData/`

Remember where you put Psychtoolbox.  This will be your `path-to-Psychtoolbox`

##### Brainard Lab Toolbox
RenderToolbox3 uses a few functions from the [David Brainard lab](http://color.psych.upenn.edu/lab/) at the [http://www.upenn.edu/](University of Pennsylvania).

You can checkout the Brainard Lab toolbox with the version control tool [Subversion](http://subversion.apache.org/), aka svn.  From a terminal, you can type:
```
svn checkout https://platypus.psych.upenn.edu/repos/toolboxes/BrainardLabToolbox/trunk BrainardLabToolbox
```
This should create a new folder called "BrainardLabToolbox".  Remember where this is.  It will be your `path-to-BrainardLabToolbox`.

#### Configuring Matlab
Once you have the RenderToolbox3 Matlab code and all the required applications and libraries, you must configure Matlab to use them.

##### Path
RenderToolbox3 needs to find Matlab functions and data files, so add the following to your Matlab path, with subfolders:
* `path-to-RenderToolbox3`
* `path-to-Psychtoolbox`
* `path-to-BrainardLabToolbox`

From the Matlab desktop, try **File** -> **Set Path...** -> **Add with Subfolders...**

##### Preferences
InitializeRenderToolbox(true)
setpref('PBRT', 'app', 'path-to-pbrt-v2-spectral')
setpref('Mitsuba', 'executable', 'path-to-mitsuba')

#### Building Mex Functions
ReadMultichannelEXR()

OpenEXR
http://www.openexr.com/index.html
http://www.macports.org/index.php
