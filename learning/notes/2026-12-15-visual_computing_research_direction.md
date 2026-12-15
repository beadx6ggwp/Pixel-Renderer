# Visual Computing Research Direction

日期: 2026-12-15

狀態: learning note / design reasoning. 本文保存研究脈絡、候選做法與取捨, 不代表已採用的 architecture decision、現有功能或實測結果. 正式方向見 [PROJECT_MAP](../../docs/PROJECT_MAP.md), workflow 見 [DEVELOPMENT](../../docs/DEVELOPMENT.md).

**Question:** Pixel-Renderer 在更廣泛的圖形與底層系統研究中應該扮演什麼角色?

系列導覽:

- Visual Computing Research Direction (本文)
- [Selective Reimplementation and Progressive Abstraction](2026-12-15-selective_reimplementation_and_progressive_abstraction.md)
- [Unix Philosophy and Composable Graphics Experiments](2026-12-15-unix_philosophy_and_composable_graphics_experiments.md)
- [Graphics Research and Engineering Workflow](2026-12-15-graphics_research_and_engineering_workflow.md)

## Question and Context

如何讓 Pixel-Renderer 不只是依序完成一個 software renderer, 而是成為長期 Visual Computing 研究的起點? 希望同時滿足:

- 從第一原理理解數學、C++、Graphics Pipeline、GPU 與底層系統.
- 親自實作值得理解的機制, 但不為了 from-scratch 的形式重製所有工具.
- 研究成熟系統的做法, 不停留在自己的實作, 也不把第三方 library 當作不可理解的 black box.
- 能快速切換 3D rendering、shader effect、GPU compute、Unity/Unreal pipeline、UI layout、image processing、computer vision 等研究問題.
- 讓有長期價值的結果可以被組合、觀察、驗證、測量、重現與維護.
- 工程設施服務於研究, 不要變成另一個需要永久維護的產品.

現有專案本來就有 Rendering Systems Lab、Engine Mirror、trusted raster baseline、learning/experiments/docs 分層的方向. 本文是對這些方向的擴充與重新審視, 不是另起爐灶.

## Identity: renderer 與研究環境是兩件事

Pixel-Renderer formal renderer 可以繼續維持 CPU-side C++ software rendering 的核心定位: rasterization 不依賴 OpenGL、DirectX 或 Vulkan 替它完成. 這個限制有教育與研究價值, 因為能直接檢查 coverage、interpolation、depth 等機制.

但整個研究環境不應繼承相同的技術限制.

~~~text
Research questions
  |
  +-- Pixel-Renderer: from-scratch software rendering track
  +-- Existing engines: Unity / Unreal / Filament / Godot
  +-- Native GPU: shader / graphics API / compute
  +-- Math and CV: Python / NumPy / Eigen / OpenCV
  +-- UI / visualization / system experiments
  |
  v
Independent experiments, shared only where useful
  |
  v
Knowledge, selected components, evidence, documentation
~~~

這是一個工作體系 (Visual Computing Laboratory), 不是必須建立一個同名 repository、application 或 framework. Pixel-Renderer 仍是有明確責任的 renderer, 可以作為某些實驗的 reference/backend/synthetic data source, 也可以完全不參與其他實驗. Engine Mirror 是有用的同題多解策略, 不是所有實驗的強制交付項目.

成功條件不是自己寫了多少行 C++, 而是能否解釋技術、在適當抽象層實作與驗證, 並將理解轉移到新問題.

## Knowledge network, not feature treadmill

原本由 SetPixel、line、triangle、depth、MVP、shader、material、command、UI 組成的 roadmap 有真實的 dependency, 適合 formal software renderer 的演進. 但不應成為其他研究的 permission gate.

| 共同概念 | 可以延伸的研究 |
| --- | --- |
| Vector space / basis / linear map | MVP、camera geometry、UI transform、coordinate conversion |
| Homogeneous coordinates / projective geometry | clipping、perspective、CV calibration、homography |
| Sampling / reconstruction | raster coverage、texture filtering、image resampling、glyph |
| Convolution / Fourier | blur、bloom、Sobel、frequency response、GPU compute |
| Numerical precision / stability | depth、matrix solve、camera pose、robust geometry |
| Graph / DAG | render graph、layout、task dependency、resource lifetime |
| Memory / ownership / lifetime | framebuffer、texture、command data、GPU buffer |
| Parallelism / architecture | SIMD、tile rasterization、compute shader、cache、scheduling |

短期 formal renderer 仍優先維持 [screen-space raster baseline](../../docs/roadmap/next_steps.md): edge function、pixel center、shared-edge rule、bbox、color/depth interpolation、depth test 與小型驗證. 但 shader effect、UI 或 CV 可以同時用獨立 experiment 研究, 不必先完成 MVP 或 engine skeleton.

## Vertical and horizontal exploration

Vertical exploration 選一個效果往下追: water/lighting effect -> shader source -> shader compiler/IR -> resource binding and graphics API -> GPU execution and memory hierarchy. 停在哪層由問題決定, 不要求每次都走到底.

Horizontal exploration 從共同數學或系統概念出發, 比較不同領域如何使用它. 例如 homogeneous coordinates 同時連接 3D projection、CV camera model、UI transform; convolution 連接 image filtering、post-processing、CV 與 compute shader; ownership 連接 C++ object、framebuffer、texture 與 command lifetime.

~~~text
                  Math / Systems foundations
                       /           \
              vertical depth     horizontal breadth
                  |                 |
        effect -> GPU execution   graphics / UI / CV
                  \                 /
                     independent experiments
~~~

Engine Mirror 是有比較價值時採用的策略, 不是每個主題的 mandatory deliverable. 可先在 Unity 或 Unreal 觀察行為, 再用最小 C++ model 解釋其中一個 mechanism; 也可以從 software renderer 出發, 回到 production pipeline 比較. 不把大型 engine 的 class hierarchy 當作個人 renderer 的必經終點.

## Representative experiments

| 問題 | 最小組合 | 可深入的方向 |
| --- | --- | --- |
| Triangle coverage | CPU image + rasterizer + known triangles | top-left, fixed-point, SIMD, tiled |
| Projection explorer | GLM/educational math + geometry + debug view | homogeneous clipping, depth precision, camera |
| Shader effect | shader playground + parameters | noise, SDF, lighting, sampling |
| GPU compute | buffers + compute + readback + CPU reference | reduction, scan, shared memory, synchronization |
| UI layout | rect/constraints + layout + optional 2D display | measure/arrange, input, draw commands, text |
| Image filtering | same input + own filter/OpenCV/GPU + diff | convolution, frequency, border modes, memory |
| CV camera geometry | known 3D points + projection + OpenCV pose estimate | reprojection error, noise, conditioning |
| Engine pipeline | Unity/Unreal + capture/debugger + focused model | URP/HDRP/SRP, RDG/RHI, pass dependencies |
| Software GPU / FPGA | validated raster reference + alternate implementation | hardware contract, fixed-point, conformance |

例: Camera model s*[u v 1]^T = K[R|t]*[X Y Z 1]^T. 可用已知 camera/geometry 產生 synthetic observation, 再用 OpenCV solvePnP 估計 pose, 比較 ground truth/reprojection residual. CV 是 inverse problem, 不代表 renderer 有唯一反函式.

例: Gaussian blur 可用 NumPy 探索 kernel 與 Fourier response, 手刻 C++ convolution 理解 memory access/border handling, 使用 OpenCV 比較, 需要時做 GPU compute 或 engine bloom. 不是每個 filter 都要走完所有層, 更不必一律進 renderer core. 比較前統一 kernel、border、precision、color space.

例: Unreal RDG 的一個可獨立研究的 slice 是 A writes X, B reads X/writes Y, C reads Y. 用小 DAG 探索 dependencies、hazards、resource lifetime, 而不重製 Unreal. Engine-specific project 可以獨立保存, 透過 capture/data 互相驗證.

## Decision summary and open questions

目前較穩定的方向:
- First Principles + selective reimplementation + progressive abstraction.
- 以研究問題選擇深度、implementation 和 tool.
- Pixel-Renderer 保持可信的 software rendering 主幹, wider research 可用其他工具.
- Library-first composition; explicit contracts; reuse/extract from real use cases.
- 區分 educational/reference/practical code, 只維護有長期價值的能力.
- Learning、exploration、research experiment、engineering 使用不同程度的流程.
- 重視 independent evidence、observability、reproducibility, 不讓 CI 成為所有學習的 gate.

仍待具體實驗或 review 決定:
- Formal math 是否採 GLM, 何時導入, 哪些 educational/reference code 值得保留.
- Framebuffer/RenderTarget 與 display boundary 的實際 interface.
- 何時由 makefile 演進 CMake, 選擇哪些 dependency/toolchain.
- 測試 framework、CI matrix、image diff、benchmark 的最小實際方案.
- 哪些 shared component 值得抽取; 是否需要 Workbench.
- 哪些研究需要 separate project, GPU API、shader compiler 或 engine.

不把這些問題直接變成 roadmap commitments. 下一次開始時, 先選一個具體問題.

## Reading map

以下是後續查閱與驗證的入口, 非本次對最新 external source/CI 的完整審核.

- [sokol](https://github.com/floooh/sokol) / [Falcor](https://github.com/NVIDIAGameWorks/Falcor) / [bgfx examples](https://bkaradzic.github.io/bgfx/examples.html): small components and rendering research.
- [Slang](https://shader-slang.org/) / [RenderDoc](https://github.com/baldurk/renderdoc): shader/compiler and graphics observability.
- [OpenCV](https://docs.opencv.org/4.x/) / [VTK](https://book.vtk.org/) / [GStreamer](https://gstreamer.freedesktop.org/documentation/): image processing, camera geometry, dataflow.
- [Unreal RDG](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine) / [Unity Manual](https://docs.unity3d.com/Manual/): production rendering architecture and tooling.

## Short conclusion

~~~text
理解上: first principles
學習上: selectively implement the mechanism
研究上: investigate existing systems and compare evidence
使用上: adopt appropriate abstractions
架構上: compose only what is needed
工程上: validate and maintain what is worth keeping
方向上: preserve freedom to explore
~~~

手刻不是永久依賴, 而是建立理解的手段. 抽象不是放棄底層, 而是讓已掌握的知識支撐下一階段研究. 最重要的長期成果是跨越 math、code、library、engine、hardware 的能力, 而非自行實作的功能數量.
