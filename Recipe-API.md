RenderToolbox3 has a RecipeAPI which facilitates working with recipes.  It gathers all the files and configuration for a recipe into a single Matlab struct, and provides utilities for making a new recipe, executing a recipe, packing up a recipe into a portable archive file, and unpacking recipe archives for renderings.

For a quick, introduction to the RecipAPI, see the [[MaterialSpherePortable Example Scene]].  It creates a recipe and packs up configuration, resources, and pre-generated scene files into a zip archive.  Then it unpacks the recipe and picks up where it left off, rendering the pre-generated scene files.  The packing up and unpacking could happen on different machines!

 