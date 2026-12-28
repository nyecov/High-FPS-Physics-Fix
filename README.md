# High FPS Physics Fix (fo4-tools fork)

High FPS Physics Fix for Fallout 4. Upstream: [AntoniX35/High-FPS-Physics-Fix](https://github.com/AntoniX35/High-FPS-Physics-Fix); Nexus: [mod 44798](https://www.nexusmods.com/fallout4/mods/44798); fork: [nyecov/High-FPS-Physics-Fix](https://github.com/nyecov/High-FPS-Physics-Fix).

## Source and release status

The public upstream repository at this fork's base commit is version **0.8.13**. The Nexus release is newer (0.8.23 at review time, 2026-12-28) and adds later fixes, including 1.11.240 support, so **the official Nexus release remains the recommended binary**. This fork exists as a custom-version base for reviewed changes to the public source; do not treat a fork build as equivalent to the newer Nexus release until upstream syncs the source.

## Fork fix

`F4SEPlugin_Load` previously returned `1` and `-1` from a `bool` function when `IEvents::Initialize()` or `IDDispatcher::InitializeDrivers()` failed. Both convert to `true`, so F4SE could report the plugin as loaded after a failed initialization. The fork logs a critical error and returns `false` in both cases, so F4SE records the load failure correctly.

This is a source-level review fix; it was not compiled or tested in this review environment (no Windows/MSVC/game). The Nexus release remains newer than this public source snapshot.

## Compatibility summary (Nexus page, checked 2026-12-28)

- Fallout 4 PC 1.10.130-1.10.163, 1.10.980-1.10.984, 1.11.159-1.11.240; VR 1.2.72. Nexus release 0.8.23 (2026-09-08) carries the Anniversary Update Compatible tag.
- Requires F4SE 0.6.20+ and Address Library for F4SE Plugins.
- ENB: disable `ForceVSync` in `enblocal.ini` and use Application Driven VSync.
- Config: `Data/F4SE/Plugins/HighFPSPhysicsFix.ini`; a `HighFPSPhysicsFix_custom.ini` can override only changed keys.
- Logs: `f4se.log` should show `HighFPSPhysicsFix.dll` loaded and there should be `HighFPSPhysicsFix.log`.

## Build

The upstream CMake project expects `CommonLibF4Path` to a CommonLibF4 checkout; see `CMakeLists.txt` and `CMakePresets.json`. Build on Windows with MSVC and vcpkg as for the upstream project.
