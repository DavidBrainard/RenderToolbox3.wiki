It would be useful to have a layer of utility functions for working with RenderToolbox3 recipes. This Recipe API would sit on top of existing utilities, facilitating their use and making it easier to treat a rendering recipe as a coherent whole, rather than a collection of files.

Existing examples and utility functions should not need to be changed.  These could continue to work in the “old style”, or they could be modified to use the Recipe API as desired.

### What is a Recipe?
A RenderToolbox3 recipe is a set of files that makes up a complete set of rendering instructions.  These in include:
 - the Collada parent scene file
 - the mappings file
 - the conditions file
 - the executive script
 - any auxiliary files like spectrum definitions and textures

Presently, it is up to users to manage these files separately and to combine them into a cohesive set of rendering instructions.  The Recipe API would provide data structures and utility functions that make it easy to create, execute, and archive a recipe as an intuitive unit.

### Recipe Data Struct
The Recipe API should be centered around a Recipe Struct, which would contain references to individual recipe files and other useful data.

Several basic data fields would be required when creating a Recipe Struct.  Many of these fileds correspond to variables that are declared at the top of a typical example scene executive script:
 - executiveScriptFile
 - parentSceneFile
 - conditionsFile
 - mappingsFile
 - hints
 - versionInfo
 - executiveScriptUserData

The Recipe Struct should also contain derived data fields and rendering data that are generated from the basic data fields above.  Including derived data fields would provide convenient access to these fields and allow field data to persist across various functions.  Some of these would be the results of parsing individual recipe files.  Others would be actual rendering results:
 - conditions (name-value pairs, as from ParseConditions())
 - mappings (struct of mappings objects, as from ParseMappings())
 - nativeScenes (cell array of scene descriptions, as from MakeSceneFiles())
 - renderings (cell array of renderings, as from BatchRender())
 - images (cell array of images, as from MakeSensorImages())
 - montages (cell array of images, as from MakeMontage())
 - errorData (array of errors or exceptions from the most recent Recipe API function)

It should be easy to create a new recipe and start configuring it.  The simplest recipe would be a struct with all the expected fields, and none of them filled in.  It should also be easy to supply several raw fields when making a new recipe.  RenderToolbox3 version info should be filled in automatically when the recipe is created.  If conditionsFile or mappingsFile is provided, it should be parsed right away the results should be added to the appropriate derived field.  If hints is not provided, default hints should be added to the hints field.
recipe = NewRecipe(executiveScript, parentSceneFile, conditionsFile, mappingsFile, hints)

The recipe API should have functions to archive an entire recipe to disk, and also unarchive it back.  It could even zip the recipe using Matlab’s zip().  The zip archive would contain a mat-file that contains the recipe struct.  By default, the struct would be saved with only raw fields, and derived fields cleared out.  The user could choose to also save derived fields.  It would also contain copies of other files that are referenced from the recipe struct.  The archived recipe struct would have its file references changed to point to the copies in the archive.
zipFileName = ArchiveRecipe(recipe, zipFileName, saveDerivedData)
recipe = UnarchiveRecipe(zipFileName)

Once a user has a recipe, it should be easy to invoke recipe utilities.  These would fill in derived fields of the recipe.  A utility like renderRecipe() would have preconditions, like parsing the conditions file, parsing the mappings file, and generating native scene files.  Recipe utilities should check for preconditions and attempt to satisfy any preconditions automatically.  Recipe utilities should attempt to save errors and catch exceptions, and add them to the recipe’s errorData field, and print warnings, instead of crashing.  This should facilitate debugging for large unattended batch jobs. 
recipe = ReadRecipeMappings(recipe)
recipe = ReadRecipeConditions(recipe)
recipe = MakeRecipeSceneFiles(recipe)
recipe = RenderRecipe(recipe)
recipe = MakeRecipeMontage(recipe, etc.)
recipe = MakeRecipeSensorImages(recipe, etc.)

An additional top-level recipe utility would invoke the recipe’s executive script.  This would be the expected way to execute most recipes.  The executive script would be written by users, and might want to refer to the recipe’s executiveScriptUserData, which would be supplied by users.  The executive script could invoke RenderToolbox3 utilites in the “old” style, or invoke the recipe utilities above.
recipe = ExecuteRecipe(recipe)

During analysis, it should be convenient to work from recipe that was recently executed, or a recipe with derived data that was recently unarchived.  Analysis scripts would have easy access to derived fields like mappings and conditions.

There should be a utility for getting numerical rendering data out of a recipe.  It should be possible to get all data, or a subset of data by index or image name.  The data should be a struct array that contains metadata and multi-spectral data, as saved by BatchRender.
data = getRecipeRenderingData(recipe, indexesOrImageNames)

There may be additional utilities for getting data out of a recipe that I haven’t thought through yet.
images = getRecipeImageData(recipe, etc.)
montages = getRecipeMontageData(recipe, etc.)

This would be a significant new feature.  I think it would take a week to write, test, and document.