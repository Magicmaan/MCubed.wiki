### Saving
Models are cached to session storage when using the program, allowing you to reload / restore the page.
To save a model for later use, do File > Save. This will save it to local storage, and can be accessed through the start-up screen
 > Note: You MUST do File > Save to save to local storage, otherwise the model will be deleted upon closing browser

### Importing
MCubed is currently capable of importing bbmodels, with some restrictions
The model must:
 * Be a modded entity
 * Have Box uv
 * Have no groups ` this can be done by Resolve Group under context menu `
 * have pivot points be same as position ` this can be done using center pivot `
> This must be done within blockbench currently for the model to import correctly

Importing can be done by selecting Open on the start-up screen

### Exporting
MCubed is currently capable of exporting the model to GLTF

Exporting can be done by File > Export
