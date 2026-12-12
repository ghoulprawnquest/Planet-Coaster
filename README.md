# Planet‑Coaster

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-7c3aed?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-2563eb?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-1d4ed8?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-16a34a?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

Planet‑Coaster is a modern, cross‑platform simulation engine for creating, sharing, and playing elaborate amusement‑park and space‑theme roller‑coaster experiences. Built on a modular architecture, it offers an intuitive visual editor, a robust physics engine, and an extensible plugin system. Whether you’re a hobbyist designing a single coaster or a developer building a full‑scale theme‑park, Planet‑Coaster gives you the tools to bring your ideas to life with realistic dynamics, stunning graphics, and a vibrant community.

---

## Overview

Planet‑Coaster is more than a simple coaster designer. It is a full simulation environment that models realistic vehicle dynamics, track physics, and environmental interactions. The engine runs on Windows, macOS, Linux, and even WebAssembly, allowing users to experience their creations on a wide variety of devices. The project is open source, with a permissive license that encourages experimentation and collaboration. The core of the engine is written in C++ for performance, while the UI and scripting layers are provided in a high‑level language (Python / Lua) to keep the workflow accessible.

Key goals of Planet‑Coaster:

- **Realistic physics** – Accurate modeling of track forces, vehicle dynamics, and environmental effects.
- **High‑quality visuals** – PBR rendering pipeline, dynamic lighting, and support for custom shaders.
- **Extensibility** – A plugin architecture that allows third‑party developers to add new ride types, vehicles, and tools.
- **Community‑driven** – Built-in sharing, rating, and modding support, with an integrated marketplace for assets.
- **Cross‑platform** – Native binaries for desktop and web, with a responsive UI that adapts to different screen sizes.

The repository contains everything you need to compile the engine, run the editor, and start creating your own rides. The documentation below walks you through the configuration, usage, and common troubleshooting scenarios.

---

## Key Features

- **Intuitive Visual Editor** – Drag‑and‑drop track pieces, place scenery, and tweak ride parameters without writing code.
- **Dynamic Weather System** – Real‑time weather changes (rain, fog, wind) that affect ride physics and lighting.
- **Modular Ride Types** – Classic wooden and steel coasters, inverted rides, drop towers, water rides, and more.
- **Custom Vehicle Designer** – Build your own cars or boats with adjustable mass, suspension, and aerodynamics.
- **Physics‑Based Collision Detection** – Accurate collision handling between vehicles, track, and environmental objects.
- **High‑Performance Rendering** – Instanced rendering, LOD management, and GPU‑side culling for large parks.
- **Scripting API** – Expose game objects to Python or Lua scripts for dynamic behavior (e.g., custom ride controllers).
- **Plugin System** – Load, unload, and manage plugins at runtime, including asset packs and UI extensions.
- **Online Asset Marketplace** – Publish and download custom tracks, scenery, and ride vehicles.
- **Comprehensive Documentation** – Detailed API reference, tutorial series, and sample projects.
- **Accessibility** – Supports high‑contrast themes, adjustable UI scaling, and keyboard shortcuts.

---

## Configuration

Before you start, you must ensure your environment is correctly set up. Planet‑Coaster relies on a few external libraries and tools; the following steps cover the most common configurations.

### 1. System Requirements

| Platform | Minimum | Recommended |
|----------|---------|-------------|
| Windows 10/11 | 4 GB RAM, Intel i5 / AMD Ryzen 3, DirectX 12 | 8 GB RAM, Intel i7 / AMD Ryzen 5, DirectX 12 / Vulkan |
| macOS 12+ | 4 GB RAM, Apple Silicon or Intel i5, Metal | 8 GB RAM, Apple Silicon or Intel i7, Metal |
| Linux (Ubuntu 22.04+) | 4 GB RAM, Intel i5 / AMD Ryzen 3, OpenGL 4.6 | 8 GB RAM, Intel i7 / AMD Ryzen 5, Vulkan |
| WebAssembly | Modern browser (Chrome, Firefox, Edge) | Latest browser with WebGL 2.0 |

### 2. Development Dependencies

| Dependency | Version | Notes |
|------------|---------|-------|
| CMake | 3.20+ | Build system generator |
| Git | 2.30+ | For source control |
| Python 3.10+ | Required for scripts and tooling |
| Vulkan SDK | 1.3+ | For Vulkan builds (optional) |
| OpenGL 4.6 | Included in most drivers |
| SDL2 | 2.0.22+ | Windowing and input abstraction |
| Assimp | 5.0+ | Asset import |
| GLM | 0.9+ | Math library |
| ImGui | 1.90+ | Immediate‑mode UI |
| Boost | 1.75+ | Utility libraries |

### 3. Build Instructions

#### Windows (Visual Studio 2022)

```powershell
git clone https://github.com/yourorg/Planet-Coaster.git
cd Planet-Coaster
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

#### macOS (Xcode 15)

```bash
git clone https://github.com/yourorg/Planet-Coaster.git
cd Planet-Coaster
cmake -S . -B build -G Xcode -DCMAKE_OSX_ARCHITECTURES=arm64,x86_64
cmake --build build --config Release
```

#### Linux (Ubuntu 22.04)

```bash
git clone https://github.com/yourorg/Planet-Coaster.git
cd Planet-Coaster
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
```

#### WebAssembly (Emscripten)

```bash
git clone https://github.com/yourorg/Planet-Coaster.git
cd Planet-Coaster
mkdir build && cd build
emcmake cmake .. -DCMAKE_BUILD_TYPE=Release
emmake make -j$(nproc)
```

### 4. Runtime Configuration

After building, the binary will look for a configuration file named `planet_coaster.cfg` in the same directory. A sample configuration is provided:

```ini
[General]
window_width = 1280
window_height = 720
fullscreen = false
vsync = true

[Physics]
gravity = 9.81
vehicle_mass = 1000
track_material = steel

[Rendering]
shader_quality = high
shadow_quality = medium
texture_filtering = anisotropic
```

You can edit these settings with any text editor. The application will reload the file automatically when you press **Ctrl+R**.

---

## Usage Steps

Below is a step‑by‑step guide to creating a simple coaster, from launching the editor to exporting the finished project.

### 1. Launch the Editor

Run the executable (`PlanetCoaster.exe`, `PlanetCoaster.app`, or `planet_coaster`). The splash screen will display build information and a progress bar. Once ready, the main workspace opens.

### 2. Create a New Project

- Click **File → New Project**.
- Name your project (e.g., *Space Odyssey*).
- Choose a location on disk; the editor will create a folder containing all assets, scenes, and build outputs.
- Click **Create**.

The editor will open a blank scene with a default camera positioned at the origin.

### 3. Add Track Pieces

The **Track Palette** on the left lists all available track modules. To place a module:

1. Drag the desired piece from the palette onto the viewport.
2. Click to confirm placement; the module snaps to the grid.
3. Use the **Move**, **Rotate**, and **Scale** tools (hotkeys: **W**, **E**, **R**) to adjust the piece.
4. Connect pieces by aligning the connectors; the editor will automatically align them.

You can also import custom track meshes via the **Assets → Import** menu.

### 4. Configure Ride Parameters

Select a track segment or the entire track:

- In the **Properties** panel, adjust the **Speed Limit**, **Brake Force**, and **Track Material**.
- For the whole ride, open **Ride Settings** from the toolbar and set global parameters such as **Gravity**, **Vehicle Mass**, and **Weather**.

### 5. Add Vehicles

From the **Vehicle Palette**, drag a car or boat onto the track. Each vehicle exposes:

- **Mass**: Influences acceleration and deceleration.
- **Suspension**: Stiffness and damping parameters.
- **Aerodynamics**: Drag coefficient.

You can duplicate vehicles to create a queue or a single‑car ride.

### 6. Apply Scenery

The **Scenery Palette** includes trees, buildings, and custom models. Drag them into the scene, then use the **Transform** tool to position them. The editor provides a **Terrain Editor** for sculpting hills and valleys.

### 7. Test the Ride

Press **Play** (F5) to enter simulation mode. Use the **Camera Controls** (WASD + mouse) to inspect the ride. Adjust ride parameters on the fly to see immediate changes. Press **Pause** to stop the simulation.

### 8. Save and Export

- **Save**: Press **Ctrl+S** to persist your scene.
- **Export**: Choose **File → Export Project** to bundle the scene, assets, and configuration into a ZIP file for sharing or deployment.

### 9. Run the Game

If you compiled the runtime (not just the editor), you can launch the standalone game:

```bash
./PlanetCoasterRuntime --project "Space Odyssey"
```

The game will load the exported scene, apply the physics and rendering settings, and allow players to ride.

---
