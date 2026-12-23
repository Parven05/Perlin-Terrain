# Perlin Terrain

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)
[![Maintenance: inactive](https://img.shields.io/badge/maintenance-inactive-orange)](#project-status)

A procedural terrain generation experiment written in C++17 using raylib and Dear ImGui. It uses Perlin noise to generate and animate a 3D wireframe heightmap.

![Perlin Terrain preview](https://github.com/user-attachments/assets/14231ded-5d8f-4e77-bd1f-d7eebe26b511)

## Features

- Perlin noise-based heightmap generation
- Animated 3D wireframe terrain
- Adjustable noise frequency and octaves
- Orbital camera and interactive ImGui controls

## Getting started

Requires Visual Studio 2022 with C++ support and vcpkg.

1. Set up vcpkg and restore raylib.
2. Open [PerlinTerrain.sln](PerlinTerrain.sln) and select **x64**.
3. Enable vcpkg manifest mode, then build and run with **F5**.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Dependencies, build and terrain controls |
| [Architecture](docs/architecture.md) | Heightmap, rendering, frame loop and current limitations |
| [Terrain generation](docs/terrain-generation.md) | Perlin noise, parameter settings and wireframe geometry |

## Project status

Development and maintenance of this project have ended. The source code and documentation are available for learning and reference. You can also fork the project and improve it under its license.

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).
