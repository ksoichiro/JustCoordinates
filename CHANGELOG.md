# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Minecraft 26.4.1 support for Fabric, NeoForge, and Forge (the Fabric build is not loadable on Quilt yet, for the same reason as on 26.4)

### Fixed

- Crash on startup with Forge 67.0.6 or later on Minecraft 26.4

## [0.13.0] - 2026-12-26

### Added

- Minecraft 26.4 support for Forge

### Fixed

- Crash on startup with NeoForge 26.4.0.6-beta or later on Minecraft 26.4. The mod now requires NeoForge 26.4.0.6-beta or later on this version
- `JsonParseException` logged at startup with Forge on Minecraft 1.21.9 and later

## [0.12.0] - 2026-12-11

### Added

- Minecraft 26.4 support for Fabric (not loadable on Quilt yet: Quilt Loader 0.30.2 reports a Fabric Loader version below the 0.20.0 that Fabric API requires)

### Changed

- Updated Gradle to 9.9.4 and Fabric Loom for 26.x to 1.20.1 (required to read Minecraft 26.4's LWJGL versions, and Gradle now needs to run on Java 25)

## [0.11.0] - 2026-12-10

### Added

- Minecraft 26.4 support for NeoForge

### Changed

- Updated Fabric Loom for Minecraft 26.x to 1.16.3 (fixes the Minecraft 26.2 Fabric build)

## [0.10.0] - 2026-09-20

### Added

- Minecraft 26.3 support for Forge

### Changed

- HUD position settings are now stored in `config/justcoordinates.toml` instead of JSON

### Fixed

- Existing HUD position settings are migrated from `config/justcoordinates.json` to TOML on first launch

## [0.9.0] - 2026-09-19

### Added

- Minecraft 26.3 support for NeoForge

### Changed

- Updated ModDevGradle to 2.0.147 (fixes a NeoForge 26.3 access-transformer handling bug that broke Minecraft's recompile step)

## [0.8.0] - 2026-09-17

### Added

- Minecraft 26.3 support for Fabric (NeoForge and Forge not yet available upstream: NeoForge's 26.3 beta patches fail to recompile Minecraft's `HolderSet`; Forge has no 26.3 build yet)

## [0.7.0] - 2026-07-25

### Added

- Share your current coordinates in chat with the `/justcoordinates share` command or an assignable "Share Coordinates" keybinding (unbound by default). The command runs client-side, so it needs no server permission
- Note: on Forge 1.16.5 and 1.17.1 the keybinding is the only way to share — those Forge versions have no client-command API

## [0.6.0] - 2026-07-15

### Added

- Configurable HUD position: choose from 6 preset positions (top-left, top-center, top-right, bottom-left, bottom-center, bottom-right) in an in-game settings screen
- Settings screen entry points: assignable "Open Settings" keybinding (unbound by default), Config button on the Forge/NeoForge Mods screen, and optional [ModMenu](https://modrinth.com/mod/modmenu) integration on Fabric
- Selected position is saved to `config/justcoordinates.json` and restored on launch
- Minecraft 1.21.6 support restored (builds were skipped in 0.5.0)

### Fixed

- HUD no longer disappears permanently on Minecraft 1.21.9+ when any Debug Options (F3+F6) entry is set to "Always", or after toggling hitboxes (F3+B) / chunk borders (F3+G); the HUD now hides only while the actual F3 debug overlay is open ([#1](https://github.com/ksoichiro/JustCoordinates/issues/1)). If the HUD overlaps always-on debug text, move it with the new HUD position setting

## [0.5.0] - 2026-06-20

### Added

- Minecraft 26.2 support for Fabric, NeoForge, and Forge

## [0.4.0] - 2026-04-11

### Added

- Minecraft 26.1.1 and 26.1.2 support for Fabric, NeoForge, and Forge

## [0.3.0] - 2026-03-29

### Added

- Minecraft 26.1 support for Fabric and NeoForge (Forge is pending due to a Forge-side startup crash)
- CurseForge release scripts

### Changed

- Upgraded Gradle wrapper from 8.14.4 to 9.4.0
- Migrated all Forge 1.21.x builds from ForgeGradle 6.x to 7.x
- Updated Fabric Loom to 1.15.5, ModDevGradle to 2.0.141
- Replaced `project.exec()` with `ProcessBuilder` in multi-version build tasks (Gradle 9 compatibility)

## [0.2.0] - 2026-02-20

### Added

- J key toggle to show/hide coordinates HUD
- Minecraft 1.16.5, 1.17.1, 1.18.2 support for Fabric and Forge
- Quilt compatibility for 1.21.10-1.21.11

### Changed

- Restructured subproject directories from flat to hierarchical layout

## [0.1.1] - 2026-02-12

### Added

- Minecraft 1.21.7-1.21.11 support
  - Quilt compatibility for 1.21.7-1.21.9 (1.21.10+ requires Fabric Loader 0.17.3+ which Quilt does not yet support)

## [0.1.0] - 2026-02-11

### Added

- XYZ coordinates HUD display in the top-left corner with gray background and white text (Bedrock Edition style)
- Format: `Position: X, Y, Z`
- Auto-hide when F3 debug screen is displayed
- Auto-hide when HUD is hidden (F1 key)
- Multi-loader support: Fabric, NeoForge, Forge
- Minecraft version support: 1.19.2, 1.20.1, 1.21.1, 1.21.3-1.21.11

[Unreleased]: https://github.com/ksoichiro/JustCoordinates/compare/v0.13.0...HEAD
[0.13.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.11.0...v0.12.0
[0.11.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/ksoichiro/JustCoordinates/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/ksoichiro/JustCoordinates/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/ksoichiro/JustCoordinates/releases/tag/v0.1.0
