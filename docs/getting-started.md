# Getting started

[Back to README](../README.md)

## Requirements

- Visual Studio 2022 with the Desktop development with C++ workload and Windows SDK.
- A compatible x64 raylib build.
- Git for cloning the repository.

Dear ImGui, rlImGui and the header-only Perlin noise library are included.

## Build and run

1. Open [PerlinTerrain.sln](../PerlinTerrain.sln) and select **Debug | x64**.
2. Open the project's properties. Under **C/C++ > General > Additional Include Directories**, add raylib's include folder and retain the existing ImGui entries.
3. Under **Linker > General > Additional Library Directories**, add raylib's library directory.
4. Under **Linker > Input > Additional Dependencies**, add raylib's library and dependencies required by your distribution (typically `raylib.lib`, `opengl32.lib`, `gdi32.lib` and `winmm.lib` for a static Windows build).
5. Build with **Ctrl+Shift+B** and run with **F5**. If using shared raylib, place its DLL beside the executable.

The checked-in project supplies the ImGui include paths. Raylib must be configured separately.

## First run

The green wireframe scrolls across a black background while the camera orbits the terrain. Use the **Terrain Controls** panel to adjust frequency (0.01–0.2) and octaves (1–8). Changes take effect on the next heightmap update.

If headers or link symbols cannot be found, check the raylib installation and make sure the libraries match the selected platform. Continue with [terrain generation](terrain-generation.md).