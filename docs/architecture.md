# Architecture

[Back to README](../README.md)

The terrain experiment is a single application. Raylib handles window management, time, the 3D camera and drawing. Dear ImGui and rlImGui provide the interactive control panel.

## Project structure

| Component | Responsibility |
| --- | --- |
| [main.cpp](../PerlinTerrain/src/main.cpp) | Creates the window, generates terrain and renders each frame. |
| [PerlinNoise.h](../PerlinTerrain/include/PerlinNoise.h) | Seeded gradient-noise functions and octave sampling. |
| [external/](../PerlinTerrain/external/) | Dear ImGui and its raylib integration. |
| [PerlinTerrain.vcxproj](../PerlinTerrain/PerlinTerrain.vcxproj) | Visual Studio project configuration. |

## Frame lifecycle

1. Read the elapsed application time and calculate the noise-coordinate offsets.
2. Fill the two-dimensional heightmap using four octaves of noise by default.
3. Update the orbital camera.
4. Build the ImGui frequency and octave controls.
5. Draw the wireframe in 3D and present the frame.

The heightmap is a vector of rows, each containing floating-point elevation values. The rendering loop reads this same data and turns each sample into a world-space vertex. The noise library is initialized once using a fixed seed.

## Extending the project

The window size, cell spacing, amplitude, and scroll speed are defined in `main.cpp`. Change them before initialization and rebuild. The current renderer draws line segments directly. This means that increasing the grid dimensions increases both the sampling and drawing work.

## Current limitations

The window, terrain update, UI, and rendering are all done in one function in `main.cpp`. Splitting up the terrain generation and drawing into different functions would make the logic easier to change and test. The frame loop also calls `rlImGuiEnd()` twice, which does the same rendering work twice.

The full heightmap is regenerated every frame and neighboring cells draw shared edges twice. The terrain is a finite wireframe grid, with no chunk management or mesh optimization. See [terrain generation](terrain-generation.md) for the sampling and drawing logic.