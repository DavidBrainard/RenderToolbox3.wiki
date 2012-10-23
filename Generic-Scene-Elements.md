RenderToolbox3 defines a few "Generic Scene Elements" that can be used with both PBRT and Mitsuba.  Scene elements include the camera, lights, shapes, and materials.  Generic scene elements makes it easier to specify scenes because elements must be declared and configured only once, instead of once per renderer.

Generic scene elements must be specified in the [mappings file](Mappings File Format), inside `Generic` blocks.  They must use [scene target](Mappings Syntax) syntax.

#### Identifying Generic Scene Elements
In order for RenderToolbox3 to define a generic scene element:
* PBRT and Mitsuba must agree on a particular behavior.
* We have to know that they agree.
* We have to know how to specify the behavior for both renderers.

So far, this makes for a short list of generic scene elements.

Consider the example of a rough metal material.  Both renderers define materials for modeling model metals, and they and parametrize the materials in similar ways.  So it would seem that both renderers should agree on metal-related behaviors.  However, the renderers use different surface microfacet models, so it's difficult to specify the same "roughness" to both renderers.

#### RenderToolbox3 Generic Scene Elements
Will there be a good way to generate this list automagically?