# Getting started

[Back to README](../README.md)

## Requirements

- Windows and Visual Studio 2022 with the **Desktop development with C++** workload, MSVC v143 and a Windows SDK.
- Git and a network connection.
- [vcpkg](https://github.com/microsoft/vcpkg) for raylib dependencies.

Dear ImGui, rlImGui and the header-only Perlin noise library are included. Retain their existing project settings.

## Build and run

### Set up vcpkg

If vcpkg is already installed and available on PATH, run `vcpkg integrate install` once if needed. Otherwise, in PowerShell, choose a directory outside the project and run:

```powershell
git clone https://github.com/microsoft/vcpkg.git
cd vcpkg
.\bootstrap-vcpkg.bat
.\vcpkg.exe integrate install
$env:Path = "$PWD;$env:Path"
```

The PATH assignment applies to this PowerShell session. You only need to enable Visual Studio's user-wide integration once per vcpkg installation.

### Restore dependencies

Open the project's root directory in the same PowerShell session. Create a local project manifest and add the dependency. Run the command to create the manifest only once.

```powershell
vcpkg new --application
vcpkg add port raylib
```

### Build in Visual Studio

1. Open [PerlinTerrain.sln](../PerlinTerrain.sln).
2. Select **Debug | x64** or **Release | x64**.
3. Open the C++ project's properties. Select **All Configurations** and **x64**. Then, under **vcpkg**, set **Use Vcpkg Manifest** to **Yes** and the triplet to `x64-windows`. Keep automatic linking enabled.
4. Build with **Ctrl+Shift+B** and run with **F5**.

Visual Studio uses vcpkg to restore, include and link the package and copy required runtime DLLs. See [Microsoft's MSBuild integration guide](https://learn.microsoft.com/en-us/vcpkg/users/buildsystems/msbuild-integration/) for details.

## First run

The green wireframe scrolls across a black background while the camera orbits the terrain. Use the **Terrain Controls** panel to adjust frequency (0.01–0.2) and octaves (1–8). Changes take effect on the next heightmap update.


## Troubleshooting

| Problem | Check |
| --- | --- |
| Dependency headers cannot be found | Verify vcpkg integration, manifest mode and the x64 triplet. |
| Library or runtime errors | Check the vcpkg build output and ensure automatic linking and app-local DLL deployment are enabled. |
| Compiler or API errors | Verify the toolset and installed raylib version. |

Terrain generation uses [siv::PerlinNoise](https://github.com/Reputeless/PerlinNoise).
