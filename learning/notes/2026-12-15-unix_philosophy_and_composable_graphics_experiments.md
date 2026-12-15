# Unix Philosophy and Composable Graphics Experiments

日期: 2026-12-15

狀態: learning note / design reasoning. 本文保存研究脈絡、候選做法與取捨, 不代表已採用的 architecture decision、現有功能或實測結果. 正式方向見 [PROJECT_MAP](../../docs/PROJECT_MAP.md), workflow 見 [DEVELOPMENT](../../docs/DEVELOPMENT.md).

**Question:** 如何像組合 Unix tools 一樣選擇必要的 graphics components, 而不為所有實驗建立統一 framework?

系列導覽:

- [Visual Computing Research Direction](2026-12-15-visual_computing_research_direction.md)
- [Selective Reimplementation and Progressive Abstraction](2026-12-15-selective_reimplementation_and_progressive_abstraction.md)
- Unix Philosophy and Composable Graphics Experiments (本文)
- [Graphics Research and Engineering Workflow](2026-12-15-graphics_research_and_engineering_workflow.md)

## System design: Unix-inspired composability

### Why not one framework?

一個統一 Graphics Workbench 看似能支援所有需求, 但如果每個 experiment 都要依賴 Engine、Scene、ResourceManager、PluginManager、ExperimentManager, 只研究 Sobel 也被迫走完整 renderer lifecycle. 這是把可選能力變成強制依賴.

採用 library-first, framework-optional: application 或 experiment 自己組合所需能力. Unix philosophy 借鑑的是單一明確責任、相容資料介面、可組合工具, 不是要求每個 graphics component 都是 process 或文字 stream.

| 組合層級 | 方法 | 用例 |
| --- | --- | --- |
| Function | pure/local function calls | image -> blur -> edge mask |
| Component | C++ object/library, reference, buffer view | rasterizer + image + presenter |
| Tool | CLI, file, process, pipe | headless render -> diff -> report |
| System | standard data format, explicit adapter | Unity/Unreal capture + Python/OpenCV analysis |

即時 graphics 通常需要 in-process 或 GPU-resident data; offline/CI workflow 才適合大量 process/file composition. 保留各自的 execution model: linear filter chain、DAG、interactive event loop、asynchronous GPU work. 不發明通用 execution graph 來統一所有問題.

### Toolbox = internal + external capabilities

候選能力 (不是一份待實作 checklist):

~~~text
Data: math, geometry, image, buffer, camera, signal
Platform: window, input, timer, presentation, file I/O
Domain: software rasterization, shader, GPU compute, layout, CV
Experiment support: parameter controls, image viewer, debug overlay,
                    camera control, inspection, capture
Engineering: build, test, compare, benchmark, profile, report
~~~

Math 可使用 GLM/Eigen, image I/O 可使用 stb 或其他 library, window 可用 Win32/SDL, UI 可用 microui/libiui/Dear ImGui, CV 可使用 OpenCV, GPU prototype 可用 sokol/SlangPy, engine study 可以直接使用 Unity/Unreal/Filament. 沒有必要把所有第三方 API 包成自製通用 interface.

### Composition root and dependencies

不要讓 rasterizer 自己建立 Window, 否則 headless test 也要初始化 UI. 讓 experiment 的 main() 或小型 application 負責組合:

~~~text
triangle lab:
  Window + Image + Rasterizer + Presenter + optional Controls

headless triangle test:
  Image + Rasterizer + test assertions

image filter:
  Image + Filter + optional Viewer

compute:
  Device/Queue + GPU Buffers + Shader + Readback + comparison
~~~

使用 CMake targets、plain functions 或現有 build tools 就能管理大部分 dependencies. 不要求 IComponent/IExperiment、plugin registry、DI container、universal backend. 有 state/lifetime 的 resource 可以用 class; 無狀態演算法可用 function. Static/dynamic polymorphism 只在替換需求、dispatch 成本與邊界足以支持時採用.

### Extraction-based design

先完成具體 experiments, 觀察重複的需求再抽取. Triangle、image filter、UI layout 可能共享 image display、parameter controls、debug overlay; 核心演算法並不相同. 允許少量重複 code, 以免過早建立不合適的 abstraction.

要抽取時確認: 真有重複需求? 相同語意還是外觀類似? 能否獨立測試? 增加的 maintenance/constraints 是否小於 reuse benefit? 會不會隱藏研究中的硬體成本?

這和現有 experiments/ 規則一致: src 不得反向依賴 learning/experiments/tests. 不在 experiments/ 內另建第二個大型 framework.

## Data contracts: interoperability before universal APIs

共同的資料語意比共同 C++ hierarchy 更重要. CPU/GPU/Engine/Python 可交換相同數據, 不必共用 binary 或 type system.

例如 ImageView 的候選內容: pointer, width, height, stride, format. 實際 contract 還要考慮:

| 面向 | 問題 |
| --- | --- |
| Shape and layout | dimensions, stride, alignment, bounds |
| Representation | integer/float, RGB/BGR/RGBA/BGRA |
| Semantics | color/depth/normal/mask, linear/sRGB, alpha |
| Ownership | owner vs borrower, allocation, mutation |
| Lifetime | validity, reallocation, asynchronous work |
| Execution | synchronization, error, resource access |
| Convention | coordinate system, units, precision, pixel center |

特別要分清 handedness、axis、matrix storage、vector multiplication order、clip/NDC depth range、image origin、color space. Formal renderer 應遵守 [rendering conventions](../../docs/foundations/rendering_conventions.md), 外部系統在必要處轉換. 不因某次 experiment 使用 OpenGL-style projection 就默默改動正式 contract.

CPU Image 與 GPU Texture 不是任意可互換的 object. Upload/readback、resource lifetime、queue synchronization 和 memory location 應保持明確, 因為這些差異本身可能是研究對象.

組合有成本. 4K RGBA8 = 3840*2160*4 = 33,177,600 bytes. 三個 pass 若各完整讀/寫一張 image, 邏輯 traffic 約 199 MB/frame, 60 FPS 約 11.94 GB/s. 這不是實測 DRAM bandwidth, cache/reuse 會影響實際 traffic. 足以提醒不要讓組件邊界無條件複製整張 buffer. 可按需求研究 views、in-place processing、buffer reuse、pass fusion、GPU-resident resources.

跨工具資料優先使用既有格式: PNG (一般 image), OpenEXR (HDR/float), NPY/明確 binary layout (numerical buffer), OBJ/glTF (mesh), PLY (point cloud), JSON/TOML/YAML (configuration/camera), CSV/JSON (measurement). 不提前發明 Universal Graphics File Format.

## Composition example: common support, different domain logic

~~~text
Triangle lab                          Image/CV lab
  Rasterization                         Filter / detector
  Geometry                              Input image
      |                                     |
      +---- optional Image Display --------+
      +---- optional Parameter Control -----+
      +---- optional Debug Overlay ---------+
~~~

Shared UI capabilities 不代表相同 render algorithm 或相同 execution model. UI layout 也可只計算 rectangles, GPU compute 也可完全 headless. 先用 simple application/CLI/Notebook 驗證各自問題, 等共用需求出現再 extract. 即使兩個 component 都輸出 image, 也不保證 ownership、color space、timing 或 CPU/GPU memory 可互換.

~~~cpp
// Illustrative composition, not current Pixel-Renderer API.
// triangle and associated types are supplied by the experiment.
void run_triangle_lab(const Triangle& triangle) {
    Image image(800, 600);
    Rasterizer raster;
    raster.draw_triangle(image.view(), triangle);
    save_png("result.png", image.view());
}
~~~

Interactive variant 可額外組合 window、input、presenter 與 parameter UI. Headless variant 不依賴 window. 實際 interface 要從目前 source / ownership boundary 與使用情境推導.

線性 filters 可用 function composition; 多 render passes 可形成 DAG; interactive UI 則有 event loop 與 state. 不需要先把這三種 model 都抽象成通用 graph execution engine.

## Repository placement and dependency direction

延續現有 directory authority:

~~~text
learning/
  mechanism, derivation, source reading, deliberately naive code
experiments/
  actual comparison, behavior probe, benchmark, architecture spike
src/
  selected formal implementation
tests/
  behavior that must remain true
docs/
  durable project rules, architecture, verification, roadmap, ADR
~~~

Experiment 可以依賴 selected src interfaces, 反向不允許. Root build 不自動掃描 learning/experiments. Small experiment 可用單一 compile command 或自己的 Makefile/CMakeLists. 不需要 exp/* 來分類所有探索; branch 是隔離不相容 repository state 或獨立 review 的工具.

Unity/Unreal/Python 等若需要各自 toolchain 和資產, 可以獨立 project, 以 data/notes/workflow 協作. 不需要現在建立 monorepo 或搬動現有目錄.

## Reassess original architectural ambitions

原本的 engine skeleton、command queue、UI、software GPU/FPGA 是可研究的方向, 不是所有 experiment 的前置條件.

- Framebuffer ownership: 目前 RenderDevice 介面持有 pointer/pitch/dimensions, Rasterizer 持有 RenderDevice pointer. 先用現有 headless path 或小型 owned target experiment 檢查 ownership, 不必先全面更換 Win32/SDL.
- Projection: 根據命名的 clip-space contract 推導 clipping plane. 不把 w < near 當通用 near-plane rule. Reverse-Z 另作 numerical precision experiment, 浮點 depth 與 integer depth 的效果不能混為一談.
- CommandQueue: representation/record/replay、resource lifetime、producer/consumer、synchronization 是不同問題. 可先使用簡單 vector of commands, 確認 snapshot/reference lifetime; 不因有 double buffer 就假定 thread safety. 固定容量 ring buffer 等具體需求後研究.
- UI: layout/input/draw commands/text/rendering 可分別實驗. 若 UI pass 停用 depth test/write, 不必僅為 overlay 清空 scene depth. 是否共用 command stream 由需求決定.
- Shader/engine: programmable stage contract 值得研究, 但 shader effects 可直接在成熟 GPU environment 探索. Material/Scene/Renderer skeleton 只有對應真實技術壓力才值得長出.
- Math/asset loading: 手刻少量核心機制即可; GLM/Eigen、現成 image/mesh library 是合法候選. 不宣告必須替換 current code, 不把 benchmark 當作已測結果.

這些是 review questions/candidate decisions, 不覆蓋現有 foundations 或指定新 API. 實作前需確認 source 和 contract.

## Reading map

以下是後續查閱與驗證的入口, 非本次對最新 external source/CI 的完整審核.

- [SwiftShader](https://github.com/google/swiftshader) / [pbrt](https://pbr-book.org/4ed/contents): software GPU, theory to implementation.
- [sokol](https://github.com/floooh/sokol) / [Falcor](https://github.com/NVIDIAGameWorks/Falcor) / [bgfx examples](https://bkaradzic.github.io/bgfx/examples.html): small components and rendering research.
- [Slang](https://shader-slang.org/) / [RenderDoc](https://github.com/baldurk/renderdoc): shader/compiler and graphics observability.
- [OpenCV](https://docs.opencv.org/4.x/) / [VTK](https://book.vtk.org/) / [GStreamer](https://gstreamer.freedesktop.org/documentation/): image processing, camera geometry, dataflow.
- [Unreal RDG](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine) / [Unity Manual](https://docs.unity3d.com/Manual/): production rendering architecture and tooling.

## Conclusion

Toolbox 是可選能力的集合, 不是新的必經 framework. 先觀察實際使用案例, 再提取 minimal interface; 保留明確資料語意、資源生命週期與硬體邊界. 目前不宣告新的 target/API/依賴, 也不要求搬動現有 repository.
