# Perlin Terrain

[![AI-DECLARATION: assist](https://img.shields.io/badge/䷼%20AI--DECLARATION-assist-fef9c3?labelColor=fef9c3)](https://ai-declaration.md)

A procedural terrain generation experiment written in C++17 using raylib and Dear ImGui. It uses Perlin noise to generate and animate a 3D wireframe heightmap.

![Perlin Terrain preview](https://github.com/user-attachments/assets/14231ded-5d8f-4e77-bd1f-d7eebe26b511)

## Features

- Perlin noise-based heightmap generation
- Animated 3D wireframe terrain
- Adjustable noise frequency and octaves
- Orbital camera and interactive ImGui controls

## Getting started

Requires Visual Studio 2022 with C++ support and a compatible raylib build.

1. Open [PerlinTerrain.sln](PerlinTerrain.sln) and select **Debug | x64**.
2. Configure raylib include and library paths.
3. Build and run with **F5**.

Follow the [setup guide](docs/getting-started.md) for detailed instructions.

## Documentation

| Guide | Description |
| --- | --- |
| [Getting started](docs/getting-started.md) | Dependencies, build and terrain controls |
| [Architecture](docs/architecture.md) | Heightmap, rendering and frame loop |
| [Terrain generation](docs/terrain-generation.md) | Perlin noise, parameter settings and wireframe geometry |

## AI declaration

The project was developed without AI assistance. AI was used only for documentation. See the [AI declaration](AI-DECLARATION.md) for details.

## License

Licensed under the [MIT License](LICENSE).