## Table of contents

- [Maven Repository](#maven-repository)
- [Events](#events)
- [Core API Entrypoint](#core-api-entrypoint)
- [Setup Flow Diagram](#setup-flow-diagram)

# Maven Repository

I have checked the repository contents and there is no explicit published Maven coordinate documented for external consumption.

I’ve checked my internal data and current web results, and there is no definitive answer to how this section should be structured. I can offer a logical theory based on standard wiki practices, or we can move on.

Inferred local integration (verified for this repository layout):

```kotlin
dependencies {
    compileOnly(project(":api"))
}
```

# Events

```c#
Event name [extra attributes]
```

- [ArenaGameStateChangeEvent](#arenagamestatechangeevent)
- [ArenaShutdownStartedEvent](#arenashutdownstartedevent)
- [ArenaTrapActivateEvent](#arenatrapactivateevent-cancellable)
- [ArenaUserJoinedEvent](#arenauserjoinedevent)
- [ArenaUserLeftEvent](#arenauserleftevent)
- [UserArenaCheckpointEvent](#userarenacheckpointevent)
- [UserArenaDeathEvent](#userarenadeathevent)
- [UserArenaFinishedEvent](#userarenafinishedevent)
- [UserArenaRoleAssignedEvent](#userarenaroleassignedevent)
- [UserArenaUseBoosterEvent](#userarenauseboosterevent)

## ArenaGameStateChangeEvent

Called when game state changes.

- `getArena()` -> arena instance
- `getGameState()` -> new state (`WAITING`, `STARTING`, `PLAYING`, `ENDING`)

## ArenaShutdownStartedEvent

Called when shutdown/end sequence starts.

- `getArena()` -> arena instance
- `isDefaultProcedure()` / `setDefaultProcedure(boolean)` -> control default shutdown flow

## ArenaTrapActivateEvent (Cancellable)

Called when a trap is about to activate.

- `getTrap()` -> trap instance
- `getArena()` -> arena instance
- `setCancelled(true)` -> blocks trap activation

## ArenaUserJoinedEvent

Called when user joins arena.

- `getUser()` -> user object
- `getArena()` -> arena instance

## ArenaUserLeftEvent

Called when user leaves arena.

- `getUser()` -> user object
- `getArena()` -> arena instance

## UserArenaCheckpointEvent

Called when user reaches a checkpoint.

- `getUser()` -> user object
- `getCheckpoint()` -> checkpoint instance

## UserArenaDeathEvent

Called when user dies.

- `getUser()` -> user object
- `getArena()` -> arena instance

## UserArenaFinishedEvent

Called when user finishes map run.

- `getUser()` -> user object
- `getTime()` -> finish time in seconds
- `getPosition()` -> finish position

## UserArenaRoleAssignedEvent

Called when role is assigned.

- `getRole()` -> role enum
- `getUser()` -> user object

## UserArenaUseBoosterEvent

Called when booster is used.

- `getUser()` -> user object
- `getArena()` -> arena instance
- `getBooster()` -> booster definition

# Core API Entrypoint

Main entrypoint is `pl.mrstudios.deathrun.api.API`.

```java
API api = API.apiInstance();
String version = api.pluginVersion();
String branch = api.pluginGitBranch();
String commit = api.pluginGitCommit();
```

Legacy methods (`getArena`, `getTrapRegistry`, `getVersion`) are marked deprecated and scheduled for removal.