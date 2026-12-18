# Procedural Terrain Generator

A C++ procedural terrain and heightmap generator using Perlin noise and LodePNG, paired with a Python Flask web visualizer (`webVisualiser/`).

**Status:** Available (C++ heightmap generators + Flask web visualizer)

## Key Capabilities

- **Perlin Noise Terrain Generation** (`advancednoise.cpp`, `firstfunction.cpp`): Generates procedural 2D heightmaps using permutation-table Perlin noise and exports PNG images via `lodepng.cpp`.
- **Web Visualizer** (`webVisualiser/app.py`, `webVisualiser/index.html`): Flask endpoint implementing Perlin noise generation for browser visualization.

## Architecture

```mermaid
flowchart LR
    Noise["C++ Perlin Noise (advancednoise.cpp)"] --> PNG["LodePNG Encoder (lodepng.cpp)"]
    PNG --> Out["heightmap.png / terrain.png"]
    Web["webVisualiser/index.html"] <--> Flask["webVisualiser/app.py (Flask + NumPy)"]
```

## Quick Start

### C++ Generator
```bash
g++ -O3 advancednoise.cpp lodepng.cpp -o terrain
./terrain
```

### Web Visualizer
```bash
cd webVisualiser
pip install flask numpy
python app.py
```

## Tech Stack
- C++ (LodePNG), Python, Flask, NumPy, HTML/JavaScript.

## License
Licensed under the [MIT License](LICENSE).