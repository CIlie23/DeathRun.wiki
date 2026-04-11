# Welcome to the Quick Setup Guide!
Here you will learn how to quickly setup a map and get started with the plugin!

### Table of contents:
   * [Quick setup checklist](#quick-setup-checklist)
      + [Create the map](#create-the-map)
      + [Edit the map](#edit-the-map)
   * [Sign queue examples](#sign-queue-examples)

> [!IMPORTANT]
> Make sure you have installed **WorldEdit** if you haven't!

## Quick setup checklist
>[!TIP]
>Remember: **/dr help** - shows all the available commands in the plugin


### Create The Map
1. Start by setting the Hub location for the plugin, you do that by typing:
```
/dr sethub
```
2. Create an arena with:
```
/dr edit create <name> - sets the name of the arena
```
3. Go to your arena and type:
```
/dr setlobby - sets the waiting lobby for the arena
```
4. Set the spawnpoint for the RUNNER and EATH:
```
/dr addspawn RUNNER - sets the spawn for the RUNNERS
/dr addspawn DEATH - sets the spawn for the DEATH
```
6. Create the starting barrier:
Select your barrier with WoldEdit and then type:
```
/dr setbarrier - creates the barrier that drops when the run starts
```
If you don't know how to do it, check out the Setting up a Barrier page.

7. Create a checkpoint for the RUNNER:
Select your barrier with WoldEdit and then type:
```
/dr cp add - creates a checkpoint for the RUNNER
```
If you don't know how to do it, check out the Checkpoints 101 page.

8. Select the finish line:
```
/dr cp setfinish <id> - selects a checkpoint as the FINISH checkpoint
```
9. Create a trap:
```
/dr trap add <type>
```
If you don't know how to do it, check out the [Trap Setup and Types](https://github.com/CIlie23/DeathRun/wiki/Trap-Setup-and-Types) page.

10. Add special blocks:

No commands needed, just place an Emerald block for Jump boost or a Redstone Block for Speed, read about it on the [Special Blocks](https://github.com/CIlie23/DeathRun/wiki/Special-Blocks) Page

11. Create a backup of your work:
```
/dr map backup <id> - creates a backup for the map, this is required in case it breaks
```
12. Fix any missing setups:
```
/dr map autofix <id> - fixes any errors or missing setups, recommended to run before saving
```
13. Save your changes:
```
/dr save - saves all the changes
```
14. View all available maps:
```
/dr map list - shows all the available maps, if you see 'setup-disabled' then you're good to go!
```
15. Join a map queue:
```
/dr join <map name> - run this to join a map queue or use the signs (example below)
```
16. Start the run manually:
```
/dr start - starts the run early without waiting for the lobby to get full
```

### Edit the map

1. Select a map to edit:
```
/dr map edit <map id> - selects the map for editing
```
2. View available checkpoints:
```
/dr cp list - lists the available checkpoints
```
3. Teleport to a checkpoint:
```
/dr cp tp <id> - teleports you to a specific checkpoint, alternatively you can click [TELEPORT]
```
4. Change the checkpoint order:
```
/dr cp setorder <id> <position> - changes the order of checkpoints
```
5. Move a checkpoint to your current location:
```
/dr cp move <id> - moves a checkpoint to your current location
```
6. Delete a checkpoint:
```
/dr cp delete <id> - deletes a specific checkpoint, alternatively you can click [DELETE]
```
## Sign queue examples

DeathRun uses sign-based queueing for lobby/map join flow.

|                                                      Join specific map                                                       |                                                       Autojoin                                                        |                                                         Leave queue                                                          |
| :--------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|     ![Join map sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMap.png)     | ![Autojoin sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoin.png) |       ![Leave sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeave.png)        |
| ![Join map output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMapOutput.png) |                                             ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoinExample.png)                                              | ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeaveOutput.png) |

General sign format reference:

![Sign format example](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signExample.png)

Alternatively, you can just use ```/dr join <map name>``` as mentioned in [Quick setup checklist](#quick-setup-checklist)

See [Commands and permissions](Commands-and-permissions) for full command syntax.