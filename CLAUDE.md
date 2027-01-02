# Project: Just Coordinates

Minecraft client-side mod displaying XYZ coordinates HUD. Multi-loader (Fabric, NeoForge, Forge) across MC 1.16.5–26.4.1.

## Build

### Prerequisites

Shared build/release tasks live in the `gradle/shared` git submodule
([minecraft-mod-gradle-scripts](https://github.com/ksoichiro/minecraft-mod-gradle-scripts)).
Initialize it after cloning:

```
git submodule update --init
```

ForgeGradle 7.0.17 has a bug (IBM_SEMERU) on Gradle 9. Run this once after cloning to build a patched version locally:

```
./scripts/build-forgegradle-local.sh
```

This publishes a patched ForgeGradle to mavenLocal. When FG 7.0.18+ is released, follow the removal instructions in the script.

Gradle 9.9+ and Fabric Loom 1.20+ (used for 26.x Fabric, see `fabric_loom_26_version`) require the JVM that runs Gradle to be Java 25 or newer. Older Loom cannot parse the `-mojang` LWJGL version names used since MC 26.4. Run `./gradlew` with `JAVA_HOME` pointing at a Java 25 JDK, even when building older MC versions.

### Commands

Build a specific platform for a target Minecraft version:

```
./gradlew :fabric:build -Ptarget_mc_version=1.21.11
./gradlew :neoforge:build -Ptarget_mc_version=1.21.11
./gradlew :forge:build -Ptarget_mc_version=1.21.11
```

Build all platforms for a version:

```
./gradlew clean build -Ptarget_mc_version=26.1 -x test
```

### Release

Release tasks come from the `gradle/shared` submodule. Build all versions and
collect JARs, then upload (tokens via `MODRINTH_TOKEN` / `CURSEFORGE_TOKEN`):

```
./gradlew release          # cleanAll + buildAll + collectJars -> build/release/
./gradlew releaseModrinth  # upload build/release/*.jar to Modrinth
./gradlew releaseCurseForge  # upload build/release/*.jar to CurseForge
./gradlew releaseAll       # releaseModrinth + releaseCurseForge (add --dry-run to check without uploading)
```

Per-version platforms (incl. Forge) come from `enabled_platforms` in
`props/{version}.properties`. Fabric builds are also tagged Quilt-compatible
(`release_quilt_compatible=true`).

## Architecture

- `common/shared/` — Version-independent code (JustCoordinates constants, HudConfig/HudPosition config model). Every platform build.gradle MUST add this dir via `srcDir` — `compileOnly project(':common')` alone compiles but silently omits these classes from the jar. It is compiled against every supported MC version including 1.16.5 (`java_version=8`), so it MUST stick to Java 8 syntax — no pattern-matching `instanceof`, `var`, switch expressions, text blocks, or records. A `git log -p -- common/shared` diff can look correct under a modern JDK and still break only the 1.16.5 build
- `common/{version}/` — CoordinatesHudRenderer + ConfigScreen, version-specific MC API
- `fabric/base/` — Shared Fabric entry point (pre-26.1 versions). Has no `fabric.mod.json` of its own, so `modImplementation include(...)` (jar nesting) on it fails `remapJar` with "Cannot nest jars into none mod jar" — only the per-version `fabric/{version}/` leaf project should nest embedded dependency jars
- `fabric/{version}/` — Fabric mod metadata; own Java source when base is incompatible (26.1+)
- `neoforge/base/` — Shared NeoForge entry point (pre-26.1 versions)
- `neoforge/{version}/` — NeoForge mod metadata; own Java source when base is incompatible
- `forge/{version}/` — Forge entry point and metadata (no base, each version has own source)
- `props/{version}.properties` — Version-specific dependency versions
- `*ForgeClient` / `*NeoForgeClient` classes — client-only registrations (config screen) isolated from the `@Mod` entry class; a `Screen`-typed lambda in the entry class crashes dedicated servers at class load even behind a dist guard. Keep new client-only registrations in these classes

### Build Plugins by MC Version

| MC Version | Fabric | NeoForge | Forge |
|------------|--------|----------|-------|
| 1.16.5 | Architectury Loom | - | Architectury Loom |
| 1.17.1–1.20.1 | Fabric Loom | - | legacyforge |
| 1.21.1–1.21.11 | Fabric Loom | ModDevGradle | ForgeGradle 7.x |
| 26.1+ | Fabric Loom (new ID) | ModDevGradle | ForgeGradle 7.x |
