# What is a global structure?
A global structure is a structure that does not have any particular positional data, in vanilla BB+, the only structure of this descriptor is the Factory Box seen in factory levels.

# What is a random structure?
Random Structures are very similar to global structures (in fact the setup is almost identical, hence them being on the same page), but are instead for randomly generated structures being used in premade levels.

# Setting up the pages
A global structure still requires you to set up a standard structure first, so refer to the dedicated page for those. (Random Structures must inherit from RandomStructureLocation instead of structure location and override CompileIntoRandom instead of Compile)

In order to add a global or random structure, you need to use a mode callback, which you can register with `EditorInterfaceModes.AddModeCallback(Action<EditorMode, bool> callback)`, where the second parameter is whether or not the specified mode is "vanilla compliant", which means that it will still work with just the loader and your mod installed. You usually should not have to worry about this, as even modded content is "vanilla complaint" as long as it still works without Studio itself installed. (aka can work in a raw bpl)

Depending on if you are adding a global or random structure, you need to add a `GlobalStructurePage` to either `globalStructures` or `globalRandomStructures`.

## GlobalStructurePage
This stores the data corresponding to your global structure.

### structureToSpawn
This is the id of the structure this page should enable when "Structure Enabled" is checked.

### nameKey
The name of the structure.

### descKey
A description of the structure.

### settingsPageType and settingsPagePath
settingsPageType determines the type to instantiate when creating the page(it should inherit from `GlobalStructureUIHandler`) and settingsPagePath is the path to the .JSON containing the page ui.