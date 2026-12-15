# Pixel-Renderer

![](docs/img1.jpg)

A first-principles C++ software renderer that performs rasterization on the CPU without OpenGL or DirectX. Learning implementations and mature libraries can coexist; independent research is not limited to this renderer.

The project starts from a Win32 framebuffer prototype and grows upward from `SetPixel()` to line drawing, triangle rasterization, depth buffer, transforms, shader-style stages, renderer structure, and debug tools.

The goal is to understand how pixels are produced by a renderer, then connect those ideas to the way Unity, Unreal, and custom engines organize cameras, materials, commands, backends, and debugging tools.

## Overview

Pixel-Renderer is currently a small Windows software rendering prototype. It creates a Win32 window, owns a DIBSection framebuffer through `ScreenManager`, and writes pixels from the CPU through `RenderDevice` and `Rasterizer`.

Current source focuses on the first visible layer of the renderer:

```text
Application
  |
  +-- ScreenManager
  |     Win32 window
  |     DIBSection framebuffer
  |     input
  |     BitBlt present
  |
  +-- RenderDevice
  |     Clear()
  |     SetPixel()
  |
  +-- Rasterizer
        DrawLine()
        DrawTriangle()
```

The next step is to make triangle rasterization more reliable before adding the larger 3D pipeline.

## Features

Current:

- Win32 window and DIBSection framebuffer.
- CPU-side `Clear()` and `SetPixel()`.
- Basic frame loop and input state.
- Bresenham-style line drawing.
- Basic bounding-box triangle fill with barycentric inside test.
- No graphics API dependency for rendering.

Planned:

- Edge-function triangle rasterization.
- Depth buffer and depth test.
- Color and depth interpolation.
- Small tests and debug views.
- SDL / Win32 display backend switching.
- Viewport / MVP transform.
- Shader-style stage boundary.
- Material and renderer structure.
- Debug UI and engine concept mapping.

## Getting Started

### Prerequisites

- Windows.
- `g++.exe`.
- GNU Make.
- Win32 libraries: `gdi32`, `user32`.

### Building

```bash
make debug
make release
make clean
```

Debug output:

```text
build/debug/PixelRenderer_debug.exe
```

Release output:

```text
build/release/PixelRenderer_release.exe
```

## Usage

Inherit from `Application` and override the lifecycle hooks:

```cpp
#include "core/application.h"

class MyApp : public Application {
public:
    MyApp() : Application(800, 600, L"PixelRenderer") {}

    void OnRender() override {
        device->Clear(0x000000);
        rasterizer->DrawLine(100, 100, 700, 500, 0x00FF00);
        rasterizer->DrawTriangle({400, 100}, {500, 300}, {300, 300}, 0xFF0000);
    }
};

int main() {
    MyApp app;
    app.Run();
    return 0;
}
```

## Directory Tree

```text
Pixel-Renderer/
  src/          formal software renderer
  learning/     notes, derivations, tutorials and learning labs
  experiments/  independent prototypes and comparisons
  docs/         project references and decisions
  makefile      formal application build
  AGENTS.md     AI collaboration guidance
```

Start a small independent experiment without creating a framework, issue or branch. Formal source does not depend on learning or experiments.

## Roadmap and reading

The next suggested renderer milestone is the [screen-space raster baseline](docs/roadmap/next_steps.md). It is not a prerequisite for independent graphics, shader, GPU, UI or CV research.

- [Project direction](docs/PROJECT_MAP.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Development workflow](docs/DEVELOPMENT.md)
- [Learning workspace](learning/README.md)
- [Experiments](experiments/README.md)
- [Technical docs index](docs/README.md)
