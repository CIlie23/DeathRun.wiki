# Welcome to the **unofficial** DeathRun wiki!
![Header](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/header.png) 

Here you will learn about all the required commands to setup a functioning deathrun minigame!

- ## Table of Contents
  * [Headers](#headers)
  * [Quick setup checklist](#quick-setup-checklist)
  * [Edit the map](#edit-the-map)
  * [Sign queue examples](#sign-queue-examples)

## Quick setup checklist
**/dr help** - shows all the available commands in the plugin

**/dr edit create <name>** - sets the name of the arena

**/dr setlobby**- sets the waiting lobby for the arena

**/dr addspawn RUNNER** - sets the spawn for the RUNNERS

**/dr addspawn DEATH** - sets the spawn for the ones that died

**/dr setbarrier**- creates the barrier that drops when the run starts

**/dr cp add**- creates a checkpoint for the RUNNER

**/dr cp setfinish <id>** - selects a checkpoint as the FINISH checkpoint

**/dr map backup <id>**- creates a backup for the map, this is required in case it breaks

**/dr map autofix <id>** - fixes any errors or missing setups, recommended to run before saving

**/dr save** - saves all the changes

**/dr map list** - shows all the available maps, if you see 'setup-disabled' then you're good to go!

**/dr join <map name>** - run this to join a map queue

**/dr start** - starts the run early without waiting for the lobby to get full


## Edit the map

**/dr map edit <map id>** - selects the map for editing

**/dr cp list** - lists the available checkpoints

**/dr cp tp <id>** - teleports you to a specific checkpoint

**/dr cp setorder <id> <position>** - changes the order of checkpoints

**/dr cp move <id>**- moves a checkpoint to your current location

## Sign queue examples

DeathRun uses sign-based queueing for lobby/map join flow.

|                                                      Join specific map                                                       |                                                       Autojoin                                                        |                                                         Leave queue                                                          |
| :--------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|     ![Join map sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMap.png)     | ![Autojoin sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoin.png) |       ![Leave sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeave.png)        |
| ![Join map output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMapOutput.png) |                                             ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoinExample.png)                                              | ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeaveOutput.png) |

General sign format reference:

![Sign format example](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signExample.png)


See [Commands and permissions](Commands-and-permissions) for full command syntax.