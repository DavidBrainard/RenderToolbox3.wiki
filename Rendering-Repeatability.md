Rendering algorithms used by PBRT and Mitsuba are stochastic because they sample light rays from an enormous space of possible light rays.  This means the output renderings will always contain some noise.  Usually we don't notice the noise: if a rendering looks "good" then a repeat rendering of the same scene should also look "good", and the two renderings should look about the same.

To check the repeatability of renderings, we rendered all of the RenderToolbox3 [Example Scenes](Example-Scene-Descriptions) twice and compared all the pairs of outputs.  To do this we used the utility functions `TestAllExampleScenes()` and `CompareAllExampleScenes()`.  Generally, each rendering and its repeated counterpart looked the same by visual inspection.  Using two some simple metrics, we found that pairs or renderings contained only small pixel differences.

#### Summary
`CompareAllExampleScenes()` produced a summary of comparisons between repeated renderings.  This demonstration repeated each of 303 distinct renderings.  Each distinct rendering represents a particular variant of a particular parent scene, as rendered by a particular renderer.

The summary plot sorts these renderings using the Relative Difference metric described below.  Only the 25 renderings with the largest Relative Differences are shown.  These were the 26 "least repeatable" renderings.

##### Correlation Coefficient
The plot on the left shows the overall correlation between repeated renderings as blue circles.  This metric treats the renderings as large arrays of pixel components, and ignores the 3-dimensional structure of the renderings (height x width x wavelength).  The comparison statistic is the correlation coefficient between the large array from the first rendering, and the large array from the second rendering.

Generally, the correlation coefficients are close to 1.  The least correlation was about 0.89, which occurred for the "reddish" variant of the [[TableSphere]] scene, as rendered by Mitsuba.  For some reason, this rendering was not as "repeatable" as other scenes.  This may have to do with how Mistuba sampled rays in the reflective area between the sphere and the table.

##### Relative Difference
The plot on the right compares individual pixel components between repeated renderings.  This metric is based on the  _difference image_ formed by subtracting pixel components in the second rendering from the corresponding components in the first.  For each pixel component, we express the absolute difference as a fraction of the component value from the first rendering.

When component values in the fist rendering (the denominator) are very small, the relative difference may appear unfairly large.  So we ignore differences where the components of the first image fall below an arbitrary threshold (1/5 of the max value).

Black circles show the mean relative difference between corresponding pixel components in the first and second renderings.  These values are generally close to 0, indicating that the pixel components generally agree.

Red crosses show the max relative difference between components.  This indicates the single spectral component of a single pixel that was the "most different" between repeated renderings.  Often this component is has an relative difference close to 50%.  50% difference may be tolerable for single pixel components, as long as most pixel components have much smaller errors.  An analogy might be made to a speck of dust on an otherwise pristine photograph.  The worst relative error occurred for a pixel component in the reddish variant of the [[TableSphere]] scene.  As above, this may relate to ray sampling in the reflective region between the sphere and table.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/CompareAllExampleScenes-summary.png]]

_Summary of the 26 "least repeatable" scenes._

#### Examples of Repeated Pairs
`CompareAllExampleScenes()` also produced a separate comparison figure for each pair of repeated renderings.  These show the first and second rendering as converted to sRGB.  They also show absolute difference images formed by subtracting the first rendering from the second, or the second from the first.  The difference images are also converted to sRGB.  All four sRGB images are scaled my maximum luminance.

Visual inspection of renderings provides another "metric" for rendering repeatability.  Here are three of the "least repeatable" renderings, selected from the summary above.  Generally, the first and second renderings look the same, and the difference images look empty or black.

The "reddish" variant of the [[TableSphere]] scene as rendered by Mitsuba gave the worst overall correlation between first and seconds renderings.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/mitsuba-reddish.png]]

_Above, Mitsuba rendered the "reddish" variant of the [[TableSphere]] scene, twice._

The "reddish" variant of the [[TableSphere]] scene as rendered by PBRT gave the worst relative error for a single pixel component, between first and second renderings.

[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/pbrt-reddish.png]]

_Above, PBRT rendered the "reddish" variant of the [[TableSphere]] scene, twice._

This green-looking square from the [[SimpleSquare]] recipe was the "most repeatable" of the 26 examples summarized above.  The overall correlation between first and second renderings was close to 1.  The average relative error between pixel components was close to 0.  The maximum pixel component error was about 50%.
[[http://davidbrainard.github.com/RenderToolbox3/ExampleScenes/RepeatRendering/pbrt-SimpleSquare-007.png]]
_Above, pbrt rendered the a green-looking square as part of the [[SimpleSquare]] recipe, twice._

#### Other Renderings
This demonstration included 277 other renderings that don't appear in the summary above.  These renderings were all "at least as repeatable" than the examples above, in the sense that they had higher rendering correlations and lower relative errors between pixel components.

#### Rendering Setup
For this demonstration, we Rendered all of the RenderToolbox3 example scenes twice, using the `TestAllExampleScenes()` utility function.  The rendering machine was a mid-2011 iMac with OS X 10.7.5 and Matlab R2012a.  We used RenderToolbox3 version 1.1 (specifically, [this commit](https://github.com/DavidBrainard/RenderToolbox3/commit/5d726845159ec45c9530e036a856cff79ba9329b)).  We used pbrt-v2-spectral (Specifically [this commit](https://github.com/ydnality/pbrt-v2-spectral/commit/cfc902021b29d641456c15576afd5c70b8109382). We used Mitsuba version 0.4.1.