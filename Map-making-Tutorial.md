**Start from the ExampleScene.**

When creating a map, You need to set few things:  

**SosigSpawners** are positions in which sosigs will spawn.  
**SosigWaypoints** are positions where sosigs will travel to (when not engaging with the player, use to set rough patrol points)  
**PlayerSpawns** are positions where player will randomly spawn/respawn in.  

Remember to reference those objects in MGR and StartArea/InitialSpawn.

Inside MGR/SosigBehavior you can choose how many sosigs can be spawned at once and how many
spawners to ignore when spawning, ordered by player proximity.
By default it's 2, so that means, that spawning will ignore the closest two spawners to the player.

### WeaponPools:
Buttons in the game are created automatically if the mod detects json files. 
Weapon pools are not tied to the map, but if You want some default pools, place json files inside the zip folder of the mod. (The same place where manifest.json, icon.png and Readme.md are stored)
