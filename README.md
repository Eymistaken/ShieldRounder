# Eymistaken's Shield Rounder

ShieldRounder is a client-side Fabric mod that visualizes the protective hemisphere of actively raised shields, with wireframe and solid render modes and a Mod Menu configuration screen.

Version 1.0.5 ships two JARs. `shield-rounder-1.0.5+26.3.jar` runs on Minecraft 26.1, 26.1.1, 26.1.2, 26.2, and 26.3 with Fabric Loader 0.19.3 or newer. `shield-rounder-1.0.5+26.4.1.jar` runs on Minecraft 26.4 and 26.4.1 with Fabric Loader 0.20.0 or newer. Both need Java 25 and Fabric API and Mod Menu releases matching your Minecraft version.

## Compatibility

These dependency combinations were used to verify the classes compiled for Minecraft 26.3, which make up the 26.3 JAR:

| Minecraft | Fabric API | Mod Menu | Development runtime Placeholder API |
| --- | --- | --- | --- |
| 26.1 | 0.145.1+26.1 | 18.0.2 | 3.0.0+26.1 |
| 26.1.1 | 0.145.4+26.1.1 | 18.0.2 | 3.0.0+26.1 |
| 26.1.2 | 0.155.3+26.1.2 | 18.0.2 | 3.0.0+26.1 |
| 26.2 | 0.153.0+26.2 | 20.0.0-alpha.1 | 3.1.0-beta.1+26.2 |
| 26.3 | 0.161.0+26.3 | 21.0.0 | 3.2.0+26.3 |

The 26.4.1 JAR is compiled against Minecraft 26.4.1, Fabric API 0.170.1+26.4.1, and Mod Menu 22.0.0, with Placeholder API 3.3.0+26.4 in the development runtime. Minecraft 26.4 removed the `Mth.clamp` overloads, which both JARs now replace with `Math.clamp`, and Fabric API passes level render events a `LevelSubmitContext` instead of a `LevelRenderContext`.

Screen ownership moved from `Minecraft` to `Gui` in 26.2. The configuration screen resolves and caches the appropriate `setScreen` method once, so closing it returns to its parent on every supported version. Rendering uses the camera position provided by Fabric's level render state, avoiding the camera accessor that was renamed between versions. Frames without an initialized camera are skipped.

Minecraft 1.21.x and older require a separate backport because their renderer and GUI APIs differ. Snapshots and future Minecraft releases are not included in the compatibility declaration.

## Build and verification

The build is a [Stonecutter](https://stonecutter.kikugie.dev/) project with one node per Minecraft version line under `versions/`. `src/` is written for 26.3, and the 26.4 node builds from sources Stonecutter rewrites using the replacements in `build.gradle`. Use Java 25:

```sh
./gradlew test
./gradlew build
./gradlew clean build collectJars --refresh-dependencies --stacktrace
```

`collectJars` copies both distributables to `build/libs/`: `shield-rounder-1.0.5+26.3.jar` and `shield-rounder-1.0.5+26.4.1.jar`. Each node also keeps its own copy in `versions/<node>/build/libs/`. Dependencies are not bundled; use releases matching the game version.

To test the 26.3 node's production bytecode with the 26.2 dependencies, first run the default build, then run:

```sh
./gradlew :26.3:test --rerun-tasks -x :26.3:compileJava \
  -Pminecraft_version=26.2 \
  -Ploader_version=0.19.3 \
  -Pfabric_api_version=0.153.0+26.2 \
  -Pmodmenu_version=20.0.0-alpha.1 \
  -Pplaceholder_api_version=3.1.0-beta.1+26.2
```

Use the corresponding dependency versions from the table for the other compatibility checks. Keep `-x :26.3:compileJava` so these checks exercise the release bytecode rather than recompiling it for each older game. Run the default build again afterward to restore the 26.3 development environment.

Automated verification covers geometry, colors, flash, deployment, and glint behavior. Release verification also checked the compiled classes' referenced API members and resolved the configuration screen setter against all five runtimes. The 26.4.1 JAR's classes are identical to those of the 1.0.5+26.4 JAR, whose referenced API members were checked against the Minecraft 26.4 client and Fabric API 0.169.2+26.4.
