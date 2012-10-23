RenderToolbox3 defines a few "Generic Scene Elements" that can be used with both PBRT and Mitsuba.  Scene elements include the camera, lights, shapes, and materials.  Generic scene elements makes it easier to specify scenes because elements must be declared and configured only once, instead of once per renderer.

Generic scene elements must be specified in the [mappings file](Mappings File Format), inside `Generic` blocks.  They must use [scene target](Mappings Syntax) syntax.

#### Identifying Generic Scene Elements
In order for RenderToolbox3 to define a generic scene element:
* PBRT and Mitsuba must agree on a particular behavior.
* We have to know that they agree.
* We have to know how to specify the behavior for both renderers.

So far, this makes for a short list of generic scene elements.

Consider the example of a rough metal material.  Both renderers define surface reflectance functions for modeling model metals, and they and parametrize the functions in similar ways.  So it would seem that both renderers should agree on metal-related behaviors.  However, the renderers use different surface microfacet models, so it's unclear (yet) how to specify the same "roughness" to both renderers.

#### RenderToolbox3 Generic Scene Elements
Here is the list of generic scene elements defined in RenderToolbox3.  The list uses [scene target](Mappings Syntax) syntax.  This is the syntax expected for generic scene elements in [mappings files](Mappings File Format).

`myID` on the left-hand side represents any scene element unique identifier.  Default property values for each scene element are given as right-hand values.  You should change `myID` and right-hand values when you use generic scene elements.

##### Materials
Generic materials must be declared with the category name `material`.  Generic materials replace existing materials with the same unique identifiers.

The `matte` material specifies diffuse Lambertian scattering from a rough surface.
```
myID:material:matte
myID:diffuseReflectance.spectrum = 300:0.5 800:0.5
myID:roughness.float = 0.0
```

The `ward` material specifies diffuse and anisotropic Ward specular scattering from a smooth surface.
```
myID:material:ward
myID:diffuseReflectance.spectrum = 300:0.5 800:0.5
myID:specularReflectance.spectrum = 300:0.5 800:0.5
myID:alphaU.float = 0.1
myID:alphaV.float = 0.1
```

The `metal` material specifies scattering from a rough, conducting material.
```
myID:material:metal
myID:eta.spectrum = Cu.eta.spd
myID:k.spectrum = Cu.k.spd
myID:roughness.float = 0.4
```
**Note**: the `roughness` property is experimental.  Renderers may produce different results with non-zero roughnesses.

**Note**: `Cu.eta.spd` and `Cu.k.spd` are measured spectrum files locate in the `RenderData/` sub-folder of RenderToolbox3. 

##### Lights
Generic lights must be declared with the category name `light`.  Generic lights modify existing lights with the same unique identifiers.  This allows light spectra to be changed without erasing position, orientation, and other properties specified in the modeler.

The `point` light specifies a tiny light that emits in all directions.
```
myID:light:point
myID:intensity.spectrum = '300:1.0 800:1.0'
```

The `directional` light specifies parallel light, as from a distant sun.
```
myID:light:directional
myID:intensity.spectrum = '300:1.0 800:1.0'
```

The `spot` light specifies a tiny light that emits in a conic region, with falloff at the edges.
```
myID:light:spot
myID:intensity.spectrum = '300:1.0 800:1.0'
```

**Note**: the physical units of the `intensity` property depend on the geometry of the light source.