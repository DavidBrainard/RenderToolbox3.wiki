Rendering algorithms used by PBRT and Mitsuba are stochastic because they sample light rays from an enormous space of possible light rays.  This means the output renderings will always contain some noise.  Usually we don't notice the noise: if a rendering looks "good" then a repeat rendering of the same scene should also look "good", and the two renderings should look about the same.

To check the repeatability of renderings, we rendered all of the RenderToolbox3 [Example Scenes](Example-Scene-Descriptions) twice and compared all the pairs of outputs.  To do this we used the utility functions `TestAllExampleScenes()` and `CompareAllExampleScenes()`.  Generally, each rendering and its repeated counterpart looked the same by visual inspection.  Using two some simple metrics, we found that pairs or renderings contained only small pixel differences.

#### Summary
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/CompareAllExampleScenes-summary.png]]
_Summary of the 25 "least repeatable" scenes._

#### Example Repeated Pairs
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/mitsuba-reddish.png]]
_Above, Mitsuba rendered the "reddish" variant of the [[TableSphere]] scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/pbrt-reddish.png]]
_Above, PBRT rendered the "reddish" variant of the [[TableSphere]] scene._

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/pbrt-SimpleSquare-007.png]]
_Above, pbrt rendered the a green-looking square as part of the [[SimpleSquare]] recipe._

#### Rendering Setup
For this demonstration, we Rendered all of the RenderToolbox3 example scenes twice, using the `TestAllExampleScenes()` utility function.  The rendering machine was a mid-2011 iMac with OS X 10.7.5 and Matlab R2012a.  We used RenderToolbox3 version 1.1 (specifically, [this commit](https://github.com/DavidBrainard/RenderToolbox3/commit/5d726845159ec45c9530e036a856cff79ba9329b)).  We used pbrt-v2-spectral (Specifically [this commit](https://github.com/ydnality/pbrt-v2-spectral/commit/cfc902021b29d641456c15576afd5c70b8109382). We used Mitsuba version 0.4.1.