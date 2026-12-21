# Open Water Detector

Client-only Fabric mod for Minecraft Java Edition 26.3 and 26.4.1.

Author: [darui3018823](https://github.com/darui3018823)

Source: [github.com/darui3018823/OpenWaterDetector](https://github.com/darui3018823/OpenWaterDetector)

License: BSD 2-Clause

Install the jar that matches your Minecraft version (`26.3.0.x` for 26.3, `26.4.1.x` for 26.4.1) together with Fabric Loader 0.20.1+, Fabric API, and Fabric Language Kotlin 1.14.4+ in the client instance.

When a fishing bobber is present, the mod checks the vanilla Open Water state and the vanilla rain-bonus condition every 5 ticks. It prints a chat message only when either state changes (or when a new bobber is cast):

```text
[OWD] Open Water
[OWD] Not Open Water
[OWD] Rain: Active | Bonus: Available
[OWD] Rain: Active | Bonus: Unavailable
[OWD] Rain: Inactive | Bonus: Unavailable
```

The rain status shows the world-wide weather state. The bonus status matches vanilla fishing and uses whether it is raining at the block directly above the bobber.

## Build

Minecraft 26.3 and 26.4.1 require Java 25. On Windows PowerShell:

```powershell
$env:JAVA_HOME = 'C:\Users\daruks\.jdks\jdk-25.0.4'
# Minecraft 26.3 (the default in gradle.properties)
.\gradlew.bat build
# Minecraft 26.4.1
.\gradlew.bat build -Pminecraft_version=26.4.1 -Pminecraft_dependency='~26.4' -Pfabric_api_version='0.170.0+26.4.1'
```

The mod jar is written to `build/libs/`, for example `open-water-detector-26.3.0.0.jar`.

The version is `{MinecraftMajor}.{MinecraftMinor}.{MinecraftPatch}.{BuildNum}`; see `CLAUDE.md`. Pushing a tag such as `v26.4.1.0` builds both jars and publishes them as a GitHub Release.

### Moving the default to 26.4.1

When 26.3 support is no longer needed, set `minecraft_version=26.4.1`, `minecraft_dependency=~26.4` and `fabric_api_version=0.170.0+26.4.1` (or newer) in `gradle.properties`, and remove the 26.3 entry from `.github/workflows/build.yml`.
