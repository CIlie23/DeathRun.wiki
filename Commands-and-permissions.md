## Table of contents

  - [General Commands](https://www.google.com/search?q=%23general-commands)
  - [Map Management](https://www.google.com/search?q=%23map-management)
  - [Checkpoint Management](https://www.google.com/search?q=%23checkpoint-management)
  - [Trap Management](https://www.google.com/search?q=%23trap-management)
  - [Setup & Edit Helpers](https://www.google.com/search?q=%23setup--edit-helpers)

> [\!NOTE]
> `/deathrun` is registered as an alias for `/dr`.

#### General Commands

| Command | Description |
| :--- | :--- |
| `/dr help [page]` | Shows the help menu for the plugin.
| `/dr maps` | Lists all available maps.
| `/dr join <map>` | Join a specific map.
| `/dr join <map> <player>` | Force a specific player to join a map.
| `/dr join lobby` | Join the main lobby.
| `/dr leave` | Leaves the current game.
| `/dr start` | Starts the game in your current map.
| `/dr start <map>` | Starts the game for a specific map.
| `/dr stop` | Stops the game in your current map.
| `/dr stop <map>` | Stops the game for a specific map.
| `/dr setup` | Enters setup mode.
| `/dr reload` | Reloads the plugin configuration.

#### Map Management

| Command | Description |
| :--- | :--- |
| `/dr map list` | Shows a list of all existing maps.
| `/dr map create <id> <world>` | Creates a new map entry using a specific world.
| `/dr map edit <id>` | Opens an existing map for editing.
| `/dr map delete <id>` | Permanently deletes a map.
| `/dr map enable <id>` | Enables a map for players to join.
| `/dr map disable <id>` | Disables a map (prevents joining).
| `/dr map status <id>` | Checks the current status of a map.
| `/dr map check <id>` | Runs a health check on the map configuration.
| `/dr map backup <id>` | Creates a backup of the map.
| `/dr map restore <id>` | Restores a map from a backup.
| `/dr map fixbarrier <id>` | Fixes barrier-related issues for the map.
| `/dr map autofix <id>` | Attempts to automatically fix map configuration errors.

#### Checkpoint Management

| Command | Description |
| :--- | :--- |
| `/dr cp add` | Adds a new checkpoint at your location.
| `/dr cp list` | Lists all checkpoints for the current map.
| `/dr cp delete` | Deletes a checkpoint.
| `/dr cp delclick` | Deletes a checkpoint by clicking it.
| `/dr cp move` | Moves an existing checkpoint to your location.
| `/dr cp tp` | Teleports you to a checkpoint.
| `/dr cp tp <map> <id>` | Teleports you to a specific checkpoint on a specific map.
| `/dr cp tpclick` | Teleports you to a checkpoint via click selection.
| `/dr cp setorder <id> <position>` | Changes the sequence order of a checkpoint.
| `/dr cp setname <name>` | Sets a display name for a checkpoint.
| `/dr cp setnameindex` | Sets the name index for a checkpoint.
| `/dr cp setfinish` | Marks a checkpoint as the finish line.

#### Trap Management

| Command | Description |
| :--- | :--- |
| `/dr trap add <type>` | Adds a basic trap of a specific type.
| `/dr trap add <type> <material>` | Adds a trap with a specific material.
| `/dr trap add <type> <particle>` | Adds a trap with specific particle effects.
| `/dr trap add <type> <particle> <count> <offset>` | Adds a trap with advanced particle settings.
| `/dr trap list` | Lists all traps in the current map.
| `/dr trap delete` | Deletes a trap.
| `/dr trap delclick` | Deletes a trap by clicking the trigger.
| `/dr trap tp` | Teleports you to a trap location.
| `/dr trap tpclick` | Teleports you to a trap via click selection.

#### Setup & Edit Helpers

| Command | Description |
| :--- | :--- |
| `/dr edit create <name>` | Initial setup helper for creating an arena.
| `/dr setlobby` | Sets the waiting lobby for the current map.
| `/dr sethub` | Sets the global plugin hub/lobby location.
| `/dr setbarrier [material]` | Defines the starting barrier blocks.
| `/dr addteleport` | Adds a teleportation pad.
| `/dr save` | Saves all changes and exits setup/edit mode.
| `/dr cancel` | Cancels current changes and exits setup/edit mode.