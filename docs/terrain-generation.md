# Terrain generation

[Back to README](../README.md)

Perlin noise generates smoothly varying values from coordinates. Nearby coordinates usually produce related values, which makes it suitable for continuous hills and valleys. This project uses the [siv::PerlinNoise](https://github.com/Reputeless/PerlinNoise) library with seed `123456`.

## Generate the heightmap

The window is 1200 by 800 pixels. A cell size of 12 produces 100 columns and 66 rows. Each frame, [main.cpp](../PerlinTerrain/src/main.cpp) samples the noise function for every grid point.

```cpp
double nx = x * frequency + offsetx;
double ny = y * frequency + offsetY;
float noise = static_cast<float>(perlin.octave2D_01(nx, ny, octaves));
heightMap[y][x] = noise * amplitude;
```

| Parameter | Default | Effect |
| --- | --- | --- |
| Frequency | 0.11 | Higher values create smaller, more frequent hills. |
| Octaves | 4 | Combines noise at multiple scales to add finer detail. |
| Amplitude | Random integer from 60 to 160 | Scales the vertical height of terrain. |
| Scroll speed X / Y | 0 / -2 | Moves the noise sample coordinates with elapsed time. |

Noise samples remain deterministic for the same seed and sampling coordinates. Amplitude is selected once when the application starts. Frequency and octaves can be edited while running.

## Draw the terrain

World X and Z come from the grid coordinates multiplied by cell size. World Y comes from the corresponding height. For every cell, the renderer constructs four vertices and connects them with `DrawLine3D()`.

```text
top-left ─── top-right
    │           │
bottom-left ─ bottom-right
```

The loops stop one sample before the final row and column because each cell accesses the next sample. Neighboring cells share corners and duplicate some wireframe edges.

The resulting terrain uses a perspective camera that is updated in orbital mode. To see broader hills, try a lower frequency. To see smaller-scale features, increase the octaves.

## References

- [Perlin noise library](https://github.com/Reputeless/PerlinNoise)
- [Perlin noise overview](https://en.wikipedia.org/wiki/Perlin_noise)
- [3D terrain generation coding challenge](https://www.youtube.com/watch?v=IKB1hWWedMk&t=298s)
- [The Most Famous Algorithm In Computer Graphics](https://www.youtube.com/watch?v=DxUY42r_6Cg)