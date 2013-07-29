This page is for RenderToolbox3 team members who want to make RenderToolbox3 releases.  A "release" represents a certain amount of progress made with the RenderToolbox3 code and documentation, plus repository tags that capture the state of the code and documentation with a name like `v2.0`.

You must be a RenderToolbox3 team member in order to make a release.  This means you mush have permission to push changes to the RenderToolbox3 repositories.  This also means you must have access to the "Rhino" computing cluster that RenderToolbox3 team uses for generating reference data.

### Overview
Let's assume that you've already set goals for your release using the GitHub [issue Tracker](https://github.com/DavidBrainard/RenderToolbox3/issues) and now you're ready to make a new release that captures the state of the code and documentation with the name `v2.0`.  You should create the following repository tags:
  *  `v2.0-reference-data`, for the RenderToolbox3-ReferenceData repository master branch
  *  `v2.0`, for the RenderToolbox3 main repository master branch
  *  `v2.0-docs`, for the RenderToolbox3 main repository gh-pages branch
  *  `v2.0-wiki`, for the RenderToolbox3 GitHub wiki repository master branch

Read on for some details and tips about creating each tag.

### `v2.0-reference-data`
`v2.0-reference-data`, captures the state of the RenderToolbox3 reference renderings in the[ RenderToolbox3-ReferenceData](https://github.com/DavidBrainard/RenderToolbox3-ReferenceData) repository.

It's a good idea to make this tag first, because generating reference renderings gives you a chance to review the renderings and verify that your release is working properly.

### `v2.0`
`v2.0`, captures the state of the RenderToolbox3 code in the main RenderToolbox3 repository.

### `v2.0-docs`
`v2.0-docs`, captures the state of the RenderToolbox3 HTML documentation that is generated from [Doxygen](http://www.stack.nl/~dimitri/doxygen/) comments in the RenderToolbox3 code, in the main RenderToolbox3 repository.

### `v2.0-wiki`
`v2.0-wiki`, captures the state of the RenderToolbox3 wiki documentation that is hosted at GitHub, in the GitHub wiki repository.