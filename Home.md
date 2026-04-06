## DeathRun unofficial wiki

| [Commands and <br> permissions](Commands-and-permissions) |  Setup and <br> operations   | [FAQ](Frequently-Asked-Questions) | [Developers API](Developers-API) |
| :-------------------------------------------------------: | :--------------------------: | :-------------------------------: | :------------------------------: |
|          DeathRun commands and <br> permissions           | Setup command <br> reference |  Frequently asked <br> questions  |    Events and API <br> basics    |

### Quick setup checklist

```text
/deathrun setup
/deathrun setup setname <name>
/deathrun setup setwaitinglobby
/deathrun setup addspawn RUNNER
/deathrun setup addspawn DEATH
/deathrun setup setstartbarrier
/deathrun setup addcheckpoint
/deathrun setup save
```
### Sign queue examples

DeathRun uses sign-based queueing for lobby/map join flow.

|                                                      Join specific map                                                       |                                                       Autojoin                                                        |                                                         Leave queue                                                          |
| :--------------------------------------------------------------------------------------------------------------------------: | :-------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------: |
|     ![Join map sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMap.png)     | ![Autojoin sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoin.png) |       ![Leave sign](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeave.png)        |
| ![Join map output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signJoinMapOutput.png) |                                             ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/SignAutojoinExample.png)                                              | ![Leave sign output](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signLeaveOutptu.png) |

General sign format reference:

![Sign format example](https://raw.githubusercontent.com/CIlie23/DeathRun/ver/latest/.github/assets/image/signExample.png)


See [Commands and permissions](Commands-and-permissions) for full command syntax.