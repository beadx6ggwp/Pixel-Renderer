# Pixel-Renderer Project Map

Last updated: 2026-12-15

## 1. 專案核心定位

Pixel-Renderer 是以 C++ CPU software renderer 為核心的 Rendering Systems Lab. 從 SetPixel、line、triangle 到 rendering pipeline, 學習數學、C++、memory、GPU 與系統原理. 整體 Visual Computing 研究不受 software renderer 的技術限制.

- First Principles + Selective Reimplementation: 手刻具有核心學習價值的部分, 研究成熟實作, 以數學或實驗驗證理解.
- Progressive Abstraction: 掌握當前所需的原理、representation、contract 和限制後, 可以採用成熟工具; 也可以先使用再深入. 學習用 code 不必永久成為正式 implementation.
- Independent Exploration: 各實驗依問題選擇組件、library 或 engine. 不要求所有研究都使用 Pixel-Renderer, 不預先建立統一 framework.

## 2. 知識脈絡

| 方向 | 代表問題 |
| --- | --- |
| Math / C++ / Systems | Linear Algebra, projective geometry, numerical methods, ownership, memory layout, compiler, parallelism |
| Software rasterization | Coverage, interpolation, sampling, depth, clipping |
| Rendering / GPU | Graphics API, shader effects, lighting, compute, SIMD/SIMT |
| Engine architecture | Filament, Unity, Unreal, Godot, RHI, command recording, render graph |
| Software GPU / hardware | Mesa, SwiftShader, fixed-point, FPGA golden model |
| UI / visualization | Layout, input, text, immediate-mode UI, compositor |
| Image processing / CV | Convolution, sampling, camera geometry, OpenCV |

這些領域共享數學及系統基礎, 不必提前鎖定其中一條. 可以垂直追蹤某個 mechanism 至底層, 也可以水平比較不同領域的共同概念.

## 3. Project Strategy: Pixel-Renderer + Engine Mirror

對有比較價值的問題, 用 Pixel-Renderer 理解底層 mechanism, 再觀察成熟 engine 的 abstraction、tooling、debugging 與 performance tradeoff; 亦可反向探索. Engine Mirror 是選項, 不要求每個題目完成兩套 demo.

## 4. 正式 renderer 的近期方向

目前建議建立可信的 screen-space raster baseline, 再逐步研究 viewport、transform、perspective、programmable stages. [近期實作](roadmap/next_steps.md) 保存具體範圍, [技術架構](ARCHITECTURE.md) 保存目前架構與候選演進. 這些依賴順序不限制獨立 shader、UI、CV 或其他研究.

優先理解 correctness、observability、data/ownership boundaries, 需要時再研究 performance. Material、Scene、CommandQueue、DisplayBackend、Software GPU、FPGA 等是可探索方向, 不是必須完成的產品 feature list.

## 5. 閱讀入口

| 需要了解 | 文件 |
| --- | --- |
| 目前怎麼 build/run | [README](../README.md) |
| 開發方式 | [DEVELOPMENT](DEVELOPMENT.md) |
| 當前技術規約 | [foundations](foundations/) |
| 測試與除錯 | [verification](verification/) |
| 完整研究思考 | [learning notes](../learning/notes/README.md) |

四篇研究紀錄: [研究方向](../learning/notes/2026-12-15-visual_computing_research_direction.md), [學習策略](../learning/notes/2026-12-15-selective_reimplementation_and_progressive_abstraction.md), [組合設計](../learning/notes/2026-12-15-unix_philosophy_and_composable_graphics_experiments.md), [工程流程](../learning/notes/2026-12-15-graphics_research_and_engineering_workflow.md).

[先前完整 Project Map](https://github.com/beadx6ggwp/Pixel-Renderer/blob/0284e07c864eb5651f120bce9e13d079aca2872a/docs/PROJECT_MAP.md) 保留詳細 milestone、engine mapping、career mapping 和研究脈絡. 它是歷史參考, 不取代現有 contracts 或限制研究順序.
