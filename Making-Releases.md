This page is for RenderToolbox3 team members who want to make RenderToolbox3 releases.  A "release" represents a certain amount of progress made with the RenderToolbox3 code and documentation, plus repository tags that capture the state of the code and documentation with a name like `v2.0`.

You must be a RenderToolbox3 team member in order to make a release.  This means you mush have permission to push changes to the RenderToolbox3 repositories.  This also means you must have access to the "Rhino" computing cluster that RenderToolbox3 team uses for generating reference data.

### Overview
Let's assume that you've already set goals for your release using the GitHub [issue Tracker](https://github.com/DavidBrainard/RenderToolbox3/issues) and now you're ready to make a new release that captures the state of the code and documentation with the name `v2.0`.  You should create the following repository tags:
  *  `v2.0-reference-data`, for the RenderToolbox3-ReferenceData repository master branch
  *  `v2.0`, for the RenderToolbox3 main repository master branch
  *  `v2.0-docs`, for the RenderToolbox3 main repository gh-pages branch
  *  `v2.0-wiki`, for the RenderToolbox3 GitHub wiki repository master branch

Read on for some details and tips about creating each tag.

### v2.0-reference-data
`v2.0-reference-data`, captures the state of the RenderToolbox3 reference renderings in the[ RenderToolbox3-ReferenceData](https://github.com/DavidBrainard/RenderToolbox3-ReferenceData) repository.

It's a good idea to make this tag first, because generating reference renderings gives you a chance to review the renderings and verify that your release is working properly.

This can take hours.  However, some shell scripts can make it relatively easy.

#### epic-scene-test.sh
The `epic-scene-test.sh` script will generate reference renderings in two steps.
First, the script will invoke Matlab on the Rhino head node in order to create renderer-native scene files.  This must be done on the head node because the Mitsuba Collada importer requires OpenGL.  Then, the script will render all of the renderer-native scene files using the Rhino worker nodes.  It will store the outputs at
```
/home2/brainard/render-toolbox-3/epic-scene-test/temp
/home2/brainard/render-toolbox-3/epic-scene-test/data
/home2/brainard/render-toolbox-3/epic-scene-test/images
```

Now that the renderings are generated, you should compare them to the existing reference renderings and make sure that nothing has changed in a majorly bad way.  You can access the previous set of reference data from GitHub:
```
git clone git@github.com:DavidBrainard/RenderToolbox3-ReferenceData.git
```
You can compare your new renderings to the previous set of reference data data using the `CompareAllExampleScenes()` function.

#### replace-gitub-reference-data.sh
Once you're satisfied that your release is producing correct renderings, you can replace the previous set of reference data with your new reference data.  We usually keep just one set of reference data at a time, because the data sets are quite large.  It would be cumbersome to have to clone a git repository that contained several sets of old and new reference data.

The `replace-gitub-reference-data.sh` script will replace the reference data in the RenderToolbox3-ReferenceData repository:
```
/home2/brainard/render-toolbox-3/epic-scene-test/replace-gitub-reference-data.sh
```
Before you run this script, you should edit it to specify the name of your RenderToolbox3 release:
```
RTB_VERSION="v2.0"
```
You might also need to change other constants defined near the top of the script.

Running this script is a destructive operation!  It will remove the previous set of reference data in favor of your new data.  Once the reference data are replaced, the script will create the `v2.0-reference-data` tag in the RenderToolbox3-ReferenceData repository.

### v2.0
`v2.0`, captures the state of the RenderToolbox3 code in the main RenderToolbox3 repository.

### v2.0-docs
`v2.0-docs`, captures the state of the RenderToolbox3 HTML documentation that is generated from [Doxygen](http://www.stack.nl/~dimitri/doxygen/) comments in the RenderToolbox3 code, in the main RenderToolbox3 repository.

### v2.0-wiki
`v2.0-wiki`, captures the state of the RenderToolbox3 wiki documentation that is hosted at GitHub, in the GitHub wiki repository.