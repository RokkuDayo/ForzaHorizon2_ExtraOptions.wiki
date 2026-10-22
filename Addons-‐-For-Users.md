# How Addons Work

Extra Options now has a built-in general purpose mod loader. Edits made to the game's database, invidivual carbins, string tables, and the game's audio bank list can be exported into a custom JSON format and those will be applied to the game's data at runtime without modifying the original assets. DLLs can also be loaded in-case a mod requires custom scripting.

# Installing Addons

For users, installing a mod is as simple as drag and dropping the folder for a mod inside the `mods` folder.

The `mods` folder will be in different locations depending on the translation layer you use.

## Azimuth

The `mods` folder for Azimuth will be located in Azimuth's main folder, where its main executable (Azimuth.exe) is located.

## Mezcal

The `mods` folder for Mezcal will be located where the dumped files for Forza Horizon 2 were extracted, inside the `Mount` folder.