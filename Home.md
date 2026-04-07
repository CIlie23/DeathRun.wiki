# DeathRun unofficial wiki
![Header](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/header.png) 

- ## Table of Contents
  * [Headers](#headers)
  * [Quick setup checklist](#quick-setup-checklist)
  * [Edit the map](#edit-the-map)
  * [Sign queue examples](#sign-queue-examples)

## Quick setup checklist

**/deathrun help <page>** - shows all the available commands in the plugin

**/deathrun setup setname <name>** - sets the name of the arena

**/deathrun setup setwaitinglobby** - sets the waiting lobby for the arena

**/deathrun setup addspawn RUNNER** - sets the spawn for the RUNNERS

**/deathrun setup addspawn DEATH** - sets the spawn for the ones that died

**/deathrun setup setstartbarrier**- creates the barrier that drops when the run starts

**/deathrun setup addcheckpoint** - creates a checkpoint for the RUNNER

**/deathrun setup checkpoint setfinish <id>** - selects a checkpoint as the FINISH checkpoint

**/deathrun setup maps backup <id>** - creates a backup for the map, this is required in case it breaks

**/deathrun setup maps autofix <id>** - fixes any errors or missing setups, recommended to run before saving

**/deathrun setup save** - saves all the changes

**/deathrun reload** - run this to make sure that the plugin reloaded and all changes are applied

**/deathrun setup maps list** - shows all the available maps, if you see 'setup-disabled' then you're good to go!

**/deathrun join <map name>** - run this to join a map queue

**/deathrun start** - starts the run

## Edit the map
**/deathrun setup use <map ip>** - selects the map for editing

**/deathrun setup checkpoint list** - lists the available checkpoints

**/deathrun setup checkpoint tp <id>** - teleports you to a specific checkpoint

**/deathrun setup checkpoint setorder <id> <position>** - changes the order of checkpoints

**/deathrun setup checkpoint move <id>**

## Sign queue examples

DeathRun uses sign-based queueing for lobby/map join flow.

|                                                      Join specific map                                                       |                                                       Autojoin                                                        |                                                         Leave queue                                                          |
| :--------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|     ![Join map sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMap.png)     | ![Autojoin sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoin.png) |       ![Leave sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeave.png)        |
| ![Join map output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMapOutput.png) |                                             ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoinExample.png)                                              | ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeaveOutput.png) |

General sign format reference:

![Sign format example](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signExample.png)


See [Commands and permissions](Commands-and-permissions) for full command syntax.