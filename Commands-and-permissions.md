## Table of contents

- [Player Commands](#player-commands)
- [Admin Commands](#admin-commands)
- [Basic Permissions](#basic-permissions)
- [Setup Flow Diagram](#setup-flow-diagram)

#### Player Commands

|     Command     |           Permissions            | Description                                          |
| :-------------: | :------------------------------: | :--------------------------------------------------- |
|    /deathrun    |    mrstudios.command.deathrun    | Shows the main help page                             |
| /deathrun help  |    mrstudios.command.deathrun    | Shows the main help page                             |
| /deathrun leave | mrstudios.command.deathrun.leave | Leaves current game and sends player to lobby server |

#### Admin Commands

> [!TIP]
> Setup commands are available with **mrstudios.command.deathrun.setup**.

|                  Command                   |            Permission            |                        Description                        | Valid<br>executors |
| :----------------------------------------: | :------------------------------: | :-------------------------------------------------------: | :----------------: |
|              /deathrun setup               | mrstudios.command.deathrun.setup |       Shows setup help (when setup mode is enabled)       |       Player       |
|            /deathrun setup help            | mrstudios.command.deathrun.setup |                   Alias for setup help                    |       Player       |
|       /deathrun setup setname [name]       | mrstudios.command.deathrun.setup |                  Sets arena display name                  |       Player       |
|      /deathrun setup setwaitinglobby       | mrstudios.command.deathrun.setup |                Sets waiting lobby location                |       Player       |
|  /deathrun setup addspawn [RUNNER/DEATH]   | mrstudios.command.deathrun.setup |                Adds a role spawn location                 |       Player       |
| /deathrun setup setstartbarrier (material) | mrstudios.command.deathrun.setup |       Saves barrier blocks from WorldEdit selection       |       Player       |
|       /deathrun setup addcheckpoint        | mrstudios.command.deathrun.setup | Adds checkpoint at player location using selection region |       Player       |
|        /deathrun setup addteleport         | mrstudios.command.deathrun.setup | Adds teleport pad from looked-at block to player location |       Player       |
|  /deathrun setup addtrap [type] (...args)  | mrstudios.command.deathrun.setup |            Adds trap bound to looked-at button            |       Player       |
|            /deathrun setup save            | mrstudios.command.deathrun.setup |     Disables setup mode and creates world backup zip      |       Player       |
|            /deathrun setup maps list            | mrstudios.command.deathrun.setup |     Shows a list of all the available maps      |       Player       |
|            /deathrun setup maps check           | mrstudios.command.deathrun.setup |     Checks the health of a map      |       Player       |

### Basic Permissions

Basic permissions registered in plugin metadata:

```yaml
permissions:
  mrstudios.command.deathrun:
    description: Allows using /deathrun
    default: true
  mrstudios.command.deathrun.leave:
    description: Allows using /deathrun leave
    default: true
  mrstudios.command.deathrun.setup:
    description: Allows using /deathrun setup and setup subcommands
    default: op
```