# FTB-Teams (offline-mode UUID fix)

This is a third-party fork of [FTBTeam/FTB-Teams](https://github.com/FTBTeam/FTB-Teams), based on
upstream `26.1.2.5` (Minecraft `26.1.2`). FTB Teams itself is by the FTB Team - see
https://github.com/FTBTeam/FTB-Mods-Issues for upstream mod issues.

## What is fixed

The client used to identify itself by the UUID of the authenticated client-side account
(`User#getProfileId()`). On a server running in **offline mode** the server derives each player's
UUID from their name instead, so the lookup always missed and `ClientTeamManagerImpl#isValid()`
returned `false` - leaving the teams GUI showing the red "missing data" button and unusable.

The client now resolves the local player by, in order:

1. the UUID the server assigned to it (`Minecraft#player` / the profile sent by the server),
2. the authenticated account UUID (still correct on online-mode servers),
3. the offline-mode UUID computed from the player name
   (`UUIDUtil#createOfflinePlayerUUID(name)`, the same algorithm the server uses),
4. the player name itself, as a last resort.

Presence updates are matched against the same candidates, so the client also correctly registers
itself as online (which `isValid()` requires).

## Building

This repository is built with GitHub Actions - see `.github/workflows/build.yml`. A successful run
produces `fabric/build/libs/ftb-teams-fabric-<version>.jar` and
`neoforge/build/libs/ftb-teams-neoforge-<version>.jar` as downloadable workflow artifacts.

> In this fork, `push` events do not start a workflow run (verified: several pushes produced no run,
> while a manual dispatch runs fine). Trigger the builds from the **Actions** tab ("Run workflow")
> instead: `Java CI - Build` for a plain build, and `Java CI - Build Release` with the version tag
> selected (e.g. `v26.1.2.6`) to publish a release.

To build locally instead, use JDK 25 and run:

```bash
./gradlew build
```

Both the Fabric and the NeoForge jar are produced; install the one matching your loader.
