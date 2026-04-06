## Table of contents

- [Limitation of Liability Disclaimer](#limitation-of-liability-disclaimer)
- [Supported Versions of DeathRun](#supported-versions-of-deathrun)
- [Why Setup Commands Say Setup Is Disabled](#why-setup-commands-say-setup-is-disabled)
- [Why /deathrun setup addcheckpoint Does Nothing](#why-deathrun-setup-addcheckpoint-does-nothing)
- [Scoreboard Variables](#scoreboard-variables)
- [Setup Flow Diagram](#setup-flow-diagram)

### Limitation of Liability Disclaimer

**DeathRun** should be run on a dedicated minigame world when possible.

### What DeathRun modifies in the world:

- Player inventory and role flow during game states.
- Block state for configured start barriers.
- Trap interactions linked to buttons in map regions.

> [!CAUTION]
> By using DeathRun, you accept GPLv3 license terms and operational risks typical for minigame plugins. Test on a staging server before production.

### Supported Versions of DeathRun

Verified from current project data:

- Java 21
- Paper/Spigot 1.16+
- `api-version: 1.21` in `plugin.yml`
- Required dependency: WorldEdit (7.2.9+)

### Why Setup Commands Say Setup Is Disabled

Setup commands are blocked when `arenaSetupEnabled` is false in map configuration.

Typical flow:

1. Enable setup mode in config/map data.
2. Run setup commands.
3. Run `/deathrun setup save` when done.

### Why /deathrun setup addcheckpoint Does Nothing

`addcheckpoint` reads your current WorldEdit selection for checkpoint region blocks.

If no valid selection exists, the internal location list is empty and no useful checkpoint region is saved.

### Scoreboard Variables

|     Variable     |               Description                | Requirements |
| :--------------: | :--------------------------------------: | :----------: |
|      <map>       |          Arena/map display name          |     None     |
|      <role>      |        Current player role label         |     None     |
| <currentPlayers> |        Current arena player count        |     None     |
|   <maxPlayers>   |     Max player count based on spawns     |     None     |
|     <timer>      |         Starting countdown value         |     None     |
|      <time>      |      Remaining game time in seconds      |     None     |
| <timeFormatted>  | Remaining game time formatted as `mm:ss` |     None     |
|    <runners>     |           Current runner count           |     None     |
|     <deaths>     |        Current player death count        |     None     |
|  <deathPlayers>  |       Number of DEATH-role players       |     None     |

For full version mapping, see [Release Version Compatibility](Release-Version-Compatibility).
