# VulkanTest

A basic Vulkan "Hello Triangle" application using GLFW and GLM.

## Dependencies

- A C++17 compiler
- [Vulkan SDK](https://vulkan.lunarg.com/) (loader, headers, validation layers)
- [GLFW](https://www.glfw.org/) 3.4+
- [GLM](https://github.com/g-truc/glm)
- `glslc` (ships with the Vulkan SDK / `shaderc`) to compile shaders

### Linux (Arch/Manjaro)

```sh
sudo pacman -S --needed base-devel cmake glfw glm vulkan-headers vulkan-icd-loader vulkan-validation-layers shaderc
```

### Windows

Install the [Vulkan SDK](https://vulkan.lunarg.com/), GLFW, and GLM, then open `VulkanTest.sln` in Visual Studio and build (paths are configured in `VulkanTest.vcxproj`).

The `.vcxproj` has no shader build step, so `shaders/vert.spv` and `shaders/frag.spv` must be compiled manually (from a Developer Command Prompt, with the Vulkan SDK's `Bin` folder on `PATH`) before running the app:

```bat
glslc shaders\shader.vert -o shaders\vert.spv
glslc shaders\shader.frag -o shaders\frag.spv
```

Re-run these any time `shader.vert`/`shader.frag` changes.

## Build & run (Linux, CMake)

```sh
cmake -S . -B build
cmake --build build -j$(nproc)
cd build && ./VulkanTest
```

Shaders are recompiled from `shaders/shader.vert` / `shaders/shader.frag` into `build/shaders/vert.spv` / `frag.spv` automatically as part of the build.

## Project layout

- `main.cpp` — application source
- `shaders/` — GLSL shader sources (`.vert`/`.frag`); compiled `.spv` output is gitignored and must be (re)generated per platform (see above)
- `CMakeLists.txt` — Linux/CMake build
- `VulkanTest.sln` / `VulkanTest.vcxproj` — Windows/Visual Studio build
