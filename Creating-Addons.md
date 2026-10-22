# Addon Mod JSON Creation

Information on how to use the diffing script required for generating the data used by the addon loader system.

## Database.json

Select both a vanilla gamedbRC.slt and a modified one, then drop them into the batch file. It will export a JSON with all the changes.

Place "database.json" inside the mod's folder.

Ex: "Azimuth/mods/Fast & Furious 7 Extra Car Pack/database.json"

## Carbin.json

Select both a vanilla carbin and an edited one, then drop them into the batch file. It will export a JSON with all the changes.

Place "[YOUR_CAR_NAME].carbin.json" inside a folder in your mod folder's "media/Cars" with the same name of the ZIP it belongs to.

Ex: "Azimuth/mods/Fast & Furious 7 Extra Car Pack/media/BUG_VeyronFast7_12/BUG_VeyronFast7_12.carbin.json"

## Strings.json

Select both a vanilla "*.str" string table and a modified one (ZIPs with many of them work too), then drop them into the batch file. It will export a JSON with all the changes.

Place "strings.json" inside a folder in your mod folder's "media/Cars" with the same name of the ZIP it belongs to.

Ex: "Azimuth/mods/Fast & Furious 7 Extra Car Pack/strings.json"

## Audio Bank Strings (Experimental)