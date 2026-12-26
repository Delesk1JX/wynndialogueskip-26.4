# Changelog

## 1.0.4+26.4

- Ported to Minecraft **26.4** and **26.4.1** with a single jar (Java 25 required).
- Updated to Fabric Loader 0.20.1, Fabric API 0.170.1+26.4.1, Cloth Config 26.4.173, Mod Menu 22.0.0-rc.3, and Wynntils 5.0.0-beta.5.
- Updated keybind handling for Minecraft 26.4 (`KeyMappingHelper` and `InputConstants`).
- Updated the toggle toast to the new `Gui.toastManager()` API.
- Updated the Mod Menu config screen integration to `AutoConfigClient`.
- Removed the access widener; the bound key is now read through the public Fabric API.
- Updated the license metadata to GPL-3.0-only to match the upstream project.
- Updated the build to Gradle 9.9.4 and Fabric Loom 1.20.2; Wynntils is now resolved from the Modrinth Maven repository.
