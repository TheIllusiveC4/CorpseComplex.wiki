# Overview
This is a list of mods that add stats that are supported by Corpse Complex. These mods all add additional stats or attributes to the player which could keep their values on death when supported.
# List of Supported Mod Stats
* Tough as Nails by Glitchfiend, Adubbz, and Forstride
# Configuration Options
## Tough as Nails
### Keep Thirst
Set to true to keep player thirst levels upon death. The player will respawn with the same amount of thirst as they had before.
### Minimum Thirst Level
A whole number value between 0 and 20 that sets the lowest thirst level a player can have on respawn. Since the Tough as Nails behavior has the player respawn with full thirst level, this value does not have any effect unless "Keep Thirst" is true.
### Maximum Thirst Level
A whole number value between the value set in "Minimum Thirst Level" and 20 that sets the highest thirst level a player can have on respawn. This is different from "Minimum Thirst Level" in that this takes effect regardless of whether or not "Keep Thirst" is true. This value cannot be lower than "Minimum Thirst Level", but it can be the same value as "Minimum Thirst Level" which essentially assigns a specific thirst level to give to players on respawn.
### Keep Hydration
Set to true to keep player hydration levels upon death. The player will respawn with the same amount of hydration as they had before.
### Keep Temperature
Set to true to keep player temperature levels upon death. The player will respawn with the same temperature level as they had before.