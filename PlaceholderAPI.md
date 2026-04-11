# List of PlaceholderAPI placeholders

Supported PlaceholderAPI placeholders in this plugin are documented below. These allow you to display real-time DeathRun statistics and arena information in any plugin that supports PlaceholderAPI.

## Available Placeholders

| Placeholder | Description |
| :--- | :--- |
| `%deathrun_state%` | Displays the current state of the arena. |
| `%deathrun_map%` | Displays the name of the current map. |
| `%deathrun_checkpoint%` | Displays the user's current checkpoint number. |
| `%deathrun_deaths%` | Displays the total number of deaths for the player. |
| `%deathrun_wins%` | Displays the total number of wins for the player. |
| `%deathrun_losses%` | Displays the total number of losses for the player. |
| `%deathrun_in_game%` | Displays whether the player is currently in a game. |

### Map-Specific Placeholders

These placeholders require a specific `<mapid>` to function correctly.

| Placeholder | Description |
| :--- | :--- |
| `%deathrun_map_players_<mapid>%` | Total players currently playing on the specified map. |
| `%deathrun_map_status_<mapid>%` | The current status/state of the specified map. |
| `%deathrun_map_max_players_<mapid>%` | The maximum player capacity for the specified map. |

> [\!IMPORTANT]
> Placeholder support requires [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) to be installed on your server.
