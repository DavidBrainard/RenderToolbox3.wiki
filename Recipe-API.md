RenderToolbox3 has a RecipeAPI which facilitates working with recipes.  It gathers all the files and configuration for a recipe into a single Matlab struct, and provides utilities for making a new recipe, executing a recipe, packing up a recipe into a portable archive file, and unpacking recipe archives for renderings.

For a quick, practical introduction to the RecipAPI, see the [[MaterialSpherePortable Example Scene]].  It creates a recipe and packs up configuration, resources, and pre-generated scene files into a zip archive.  Then it unpacks the recipe and picks up where it left off, rendering the pre-generated scene files.  Since recipe archives are portable, the packing up and unpacking can happen on different machines.

#### Overview
The RecipeAPI contains several functions that help with making new recipes, executing them, packing them up into archives and unpacking them, and logging progress and errors.

The RecipeAPI also maintains a *current recipe*, which can be accessed and modified from m-functions and plain old Matlab scripts.

All of these are outlined below.  See the Matlab `help()` output or low level [Function Reference](http://davidbrainard.github.com/RenderToolbox3/docs/html/index.html) for details.

#### Making a Recipe
`NewRecipe()`

`MakeRecipeMontage()`
`MakeRecipeRenderings()`
`MakeRecipeSceneFiles()`

`ReadRecipeConditions()`
`ReadRecipeMappings()`

#### Executing a Recipe
`ConfigureForRecipe()`
`ChangeToRecipeFolder()`

`ExecuteRecipe()`

`CleanRecipe()`

#### Packing Up and Unpacking a Recipe
`PackUpRecipe()`
`UnpackRecipe()`

#### Logging and Errors
`AppendRecipeLog()`
`WriteRecipeLog()`
`PrintRecipeLog()`

`GetFirstRecipeError()`

#### The Current Recipe
`CurrentRecipe()`