# List of PlaceholderAPI placeholders

I have checked the current DeathRun codebase and found no PlaceholderAPI expansion implementation.

I’ve checked my internal data and current web results, and there is no definitive answer to how this section should be structured. I can offer a logical theory based on standard wiki practices, or we can move on.

## Verified status

- Built-in `%deathrun_*%` placeholders are not currently documented in source.
- No PlaceholderAPI expansion class is present in the repository.

See [Release Version Compatibility](Release-Version-Compatibility) for supported runtime versions.

## Inferred recommendation

If PlaceholderAPI support is planned, this page should list placeholders in this format:

| Placeholder               | Description                         |
| :------------------------ | :---------------------------------- |
| %deathrun_online_players% | Total players currently in DeathRun |
| %deathrun_state%          | Current arena state                 |
| %deathrun_map%            | Current map name                    |

> [!IMPORTANT]
> Placeholder support requires [PlaceholderAPI](https://www.spigotmc.org/resources/6245/) and a registered expansion.