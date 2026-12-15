# Pixel-Renderer: 選擇性手刻、可組合實驗與研究工程流程

日期: 2026-12-15

狀態: 長篇研究與設計紀錄 (learning note). 本文整理研究方向與設計取捨, 不代表已實作的功能、已測得的效能, 或已批准的架構遷移. 正式 project direction 以 [PROJECT_MAP](../../docs/PROJECT_MAP.md) 為準, 工程流程以 [DEVELOPMENT](../../docs/DEVELOPMENT.md) 為準, 具體 renderer contract 以 foundations 與實際 source/tests 為準.

## 1. Question and Context

如何讓 Pixel-Renderer 不只是依序完成一個 software renderer, 而是成為長期 Visual Computing 研究的起點? 希望同時滿足:

- 從第一原理理解數學、C++、Graphics Pipeline、GPU 與底層系統.
- 親自實作值得理解的機制, 但不為了 from-scratch 的形式重製所有工具.
- 研究成熟系統的做法, 不停留在自己的實作, 也不把第三方 library 當作不可理解的 black box.
- 能快速切換 3D rendering、shader effect、GPU compute、Unity/Unreal pipeline、UI layout、image processing、computer vision 等研究問題.
- 讓有長期價值的結果可以被組合、觀察、驗證、測量、重現與維護.
- 工程設施服務於研究, 不要變成另一個需要永久維護的產品.

現有專案本來就有 Rendering Systems Lab、Engine Mirror、trusted raster baseline、learning/experiments/docs 分層的方向. 本文是對這些方向的擴充與重新審視, 不是另起爐灶.

## 2. Identity: renderer 與研究環境是兩件事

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

## 3. Knowledge network, not feature treadmill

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

## 4. Learning philosophy: understanding is not implementation coverage

First Principles 是理解與判斷的方式, From Scratch 是建立理解的一種手段. 兩者不能等同於「所有東西都由自己維護」.

可用的研究策略:

| 策略 | 問題 |
| --- | --- |
| Use | 如何正確使用已有的抽象? |
| Understand / Derive | 數學定義、契約、假設與限制是什麼? |
| Selective Reimplementation | 親自實作哪個關鍵機制能暴露目前不理解的問題? |
| Source Investigation | 成熟系統為何採用不同的資料表示或演算法? |
| Compare / Validate | 在相同 contract 下, 結果與成本有何差異? |
| Reuse / Integrate | 現階段應採用哪一個實作? |
| Extend | 是否有真實需求值得研究更深或提出新方案? |

這些不是固定順序. 可以先使用 library, 再帶著問題閱讀 source; 也可以先推導、手刻、驗證, 再採用成熟方案. 當新問題出現時, 可以重新打開已使用的抽象.

### 4.1 Selective Reimplementation

優先手刻能直接暴露研究問題的最小機制. 如果研究 rasterization, 不需要先寫完整 matrix library、PNG decoder、window framework. 如果研究 allocator, 可以用獨立 bump allocator 或 dynamic array 實驗, 不必讓整個 renderer 改用自己的 allocator.

第三方 library 的價值不只在速度, 還包括介面完整性、已知測試、相容性、互通性與維護成本. 成熟 library 並不保證在每個 workload 下最快或正確. 需要比較實際 contract、環境與使用方式.

### 4.2 Progressive Abstraction

掌握目前問題需要的核心知識後, 可以使用成熟抽象支援下一個研究問題. 例如:

~~~text
raw allocation + copy/move experiment
  -> understand ownership and RAII
  -> use std::vector

fixed-size matrix + transform + GLM source reading
  -> understand representation and conventions
  -> use GLM for rendering

software rasterizer + API specification
  -> understand coverage and interpolation
  -> use a GPU API when researching GPU execution

small render-pass dependency example
  -> understand resource hazards and lifetime
  -> investigate a production render graph
~~~

不要求每個主題都研究到 transistor、compiler backend 或全部 SIMD variant. 也不要求學完所有下層才可以使用上層. 重點是知道何時需要重新深入.

### 4.3 Learning Exit Criteria

在開始較深的手刻前, 先問「完成後希望自己能解釋或做到什麼?」. 可依主題選擇:

- 解釋基本定義、運算、假設與失敗案例.
- 不依賴現成答案重建最小實作.
- 解釋 data representation、ownership、lifetime 與執行成本.
- 預測一個小輸入的結果, 用 analytical test 或實驗確認.
- 閱讀至少一個相關成熟實作的關鍵路徑, 說明它為何不同.
- 能正確使用選定 abstraction, 知道何時不能直接使用或必須回到下層.

這些是依問題選擇的 checkpoint, 不是強制流程或考核表. 如果研究重心已經改變, 記下尚未深入的問題即可; 不要為了完成所有 exit criteria 而重製整套 library.

## 5. Concrete case: Matrix, C++ resources and GLM

Matrix 是很好的跨層實驗: Linear Algebra、C++ object model、memory layout、ownership、compiler optimization、CPU architecture 和 graphics transform 可以在同一個小題目中連結.

### 5.1 Mathematical representation

選定 domain/codomain basis 後, linear map T: V -> W 可用 matrix A 表示: [T(v)] = A[v]. 若 S: W -> U 由 B 表示, 則 S ∘ T 的 matrix 是 BA. 因此 C[i,j] = Σ A[i,k] B[k,j] 是 linear-map composition 的座標運算, 而不是任意定義的二維陣列乘法.

先推導 matrix-vector 和 matrix-matrix multiplication, 再延伸 translation、rotation、homogeneous coordinates、projection、normal transform. 對 orthogonal R, R⁻¹ = Rᵀ; 利用問題結構有時比通用 inverse 更合適.

### 5.2 Fixed-size object

~~~cpp
struct Mat4 {
    float m[4][4];
};
~~~

這個 representation 可以研究 value semantics、array layout、alignment、reference、const、return by value、copy elision 與 ABI. 假設 float 為 4 bytes, 元素 payload 共 64 bytes. m[i][j] 的 row-major offset 是 4i+j 個元素. sizeof(Mat4) 與 alignof(Mat4) 應在實際環境檢查.

Fixed-size matrix 不需要為元素額外配置 heap buffer, 也不表示物件一定在 stack; storage duration 和內部 representation 是不同問題.

### 5.3 Dynamic ownership: deliberate failure

為了學習 ownership, 可另外建立 dynamic matrix, 不要因此讓實際的 Mat4 採用不必要的 dynamic allocation.

以下刻意有缺陷, 不是 production code:

~~~cpp
struct DynamicMatrix {
    std::size_t rows, cols;
    float* data;
    DynamicMatrix(std::size_t r, std::size_t c)
        : rows(r), cols(c), data(new float[r * c]{}) {}
    ~DynamicMatrix() { delete[] data; }
};

DynamicMatrix a(4, 4);
DynamicMatrix b = a;  // shallow copy of owning pointer
~~~

預設 copy 使兩個 object 指向同一塊 allocation, destructor 可能造成 double free. 這是研究 RAII、Rule of Five、deep copy、move、exception safety、dangling view 的具體起點. 尺寸乘法 overflow 與 bounds 也是額外問題.

可以先手刻有限範圍的 owning class, 再改用 std::vector<float> 研究 Rule of Zero. 仍需考慮 rows/cols 與 moved-from state 的 invariant, 不能以「使用 vector」取代所有 class 設計.

Owned buffer 與 borrowed view 的區分之後可直接用於 framebuffer、image、texture staging、command payload. View 的 lifetime 不得超過 owner, reallocation 可能使 view 失效.

### 5.4 Investigate GLM, rather than clone GLM

GLM 是 graphics mathematics 的合適候選, 不是所有 numerical linear algebra 的最佳解. 研究固定尺寸 matrix 時, 可從 type_mat4x4.hpp / .inl、vec4 representation、matrix_transform、alignment configuration、tests 出發, 對照選定版本的 source.

要追問:

- 為什麼 fixed-size matrix 能以 inline column vectors 表示而不需要 owning pointer?
- operator[] 的索引語意為何? 如何和自己的 m[row][column] 對應?
- Matrix storage order 與 row/column-vector algebra convention 為什麼是兩個問題?
- Mv = x*c0 + y*c1 + z*c2 + w*c3 的 column linear combination 如何對應 implementation?
- Packed/aligned types、compiler flags、SIMD 有何條件? 哪些運算根本沒有走 SIMD?
- GLM 的 clip/depth/handedness 設定如何與 project conventions 對接?

GLM 的實際 performance 要測量, 不應只憑 library 名稱推定它一定更快. 固定 4x4 graphics transform 和大型 dynamic GEMM 也不是同一個 optimization problem. 一般 matrix decomposition、least squares、SVD 可以另外研究 Eigen、BLAS/LAPACK、SciPy.

### 5.5 Compare and move on

~~~text
educational Mat4
   + analytical examples (identity, known transforms)
   + numerical property checks
   + comparison with GLM / optionally NumPy
   + selected assembly and benchmark investigation
   -> findings
   -> choose practical math implementation for next experiment
~~~

例如 A*I = A, (AB)^T = B^T A^T. 浮點數需適當 tolerance; inverse 可檢查 residual, 並注意 conditioning. Comparison mismatch 要先檢查 indexing、convention、precision 與 input, 不是直接修改自製程式讓它與 library 相符.

效能研究可比較 direct loops、unrolled expressions、compiler auto-vectorization、少量 SIMD intrinsic. 固定 4x4 的 codegen 也可用 Compiler Explorer 觀察. 只在效能是研究問題時測量, 不要求完成所有 variants.

完成學習後, renderer 可以直接使用 glm::vec4、glm::mat4; 手刻版本可留在 learning/ 或 experiments/ 作為教材/比較基準. 若有明確觀測、特殊 precision 或 hardware golden model 需求, 才保留適當 reference implementation. 不維護一套和 GLM API 完全對等的 custom math backend, 不先建立 IMathBackend.

## 6. Implementation roles and lifecycle

| 角色 | 目標 | 後續 |
| --- | --- | --- |
| Learning / educational | 理解機制, 可保留 naive/failure case | 留在 learning/, 可封存 |
| Exploratory | 嘗試設計或效果 | 可丟棄或保存結論 |
| Experiment candidate | 驗證假設、比較替代方案 | 留在 experiments/ |
| Reference | 提供明確且經過驗證的比較基準 | 必要時維護 tests |
| Practical | 被選為長期使用的 implementation | src/ 或成熟 external library |
| Archived | 問題已回答, 不再積極維護 | 保存必要 provenance |

同一份 code 可以兼任幾種角色, 不要求每個演算法都維護三套版本. Educational 不會因為簡單就自動成為正確 reference. 第三方 library 可以同時是工具、比較對象、教材、研究對象.

Knowledge accumulates; maintained code need not accumulate. Adopt、replace、reject、defer、archive 都是有效結果. Negative result 若能避免重複研究, 值得記錄.

## 7. System design: Unix-inspired composability

### 7.1 Why not one framework?

一個統一 Graphics Workbench 看似能支援所有需求, 但如果每個 experiment 都要依賴 Engine、Scene、ResourceManager、PluginManager、ExperimentManager, 只研究 Sobel 也被迫走完整 renderer lifecycle. 這是把可選能力變成強制依賴.

採用 library-first, framework-optional: application 或 experiment 自己組合所需能力. Unix philosophy 借鑑的是單一明確責任、相容資料介面、可組合工具, 不是要求每個 graphics component 都是 process 或文字 stream.

| 組合層級 | 方法 | 用例 |
| --- | --- | --- |
| Function | pure/local function calls | image -> blur -> edge mask |
| Component | C++ object/library, reference, buffer view | rasterizer + image + presenter |
| Tool | CLI, file, process, pipe | headless render -> diff -> report |
| System | standard data format, explicit adapter | Unity/Unreal capture + Python/OpenCV analysis |

即時 graphics 通常需要 in-process 或 GPU-resident data; offline/CI workflow 才適合大量 process/file composition. 保留各自的 execution model: linear filter chain、DAG、interactive event loop、asynchronous GPU work. 不發明通用 execution graph 來統一所有問題.

### 7.2 Toolbox = internal + external capabilities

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

### 7.3 Composition root and dependencies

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

### 7.4 Extraction-based design

先完成具體 experiments, 觀察重複的需求再抽取. Triangle、image filter、UI layout 可能共享 image display、parameter controls、debug overlay; 核心演算法並不相同. 允許少量重複 code, 以免過早建立不合適的 abstraction.

要抽取時確認: 真有重複需求? 相同語意還是外觀類似? 能否獨立測試? 增加的 maintenance/constraints 是否小於 reuse benefit? 會不會隱藏研究中的硬體成本?

這和現有 experiments/ 規則一致: src 不得反向依賴 learning/experiments/tests. 不在 experiments/ 內另建第二個大型 framework.

## 8. Data contracts: interoperability before universal APIs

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

## 9. Representative experiments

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

## 10. Three development modes

| 模式 | 目標 | 最小成果 | Engineering level |
| --- | --- | --- | --- |
| Exploration | 快速理解或觀察 | code sketch、圖像或短 note | 不強制 CI |
| Research experiment | 回答具體問題 | input、method、observation、conclusion | 依問題做可重現驗證 |
| Engineering | 保留可維護 capability | contract、source、tests、必要 docs | build/test/review/CI |

~~~text
Question
  -> select learning depth and suitable tool
  -> explore / derive / selectively implement / read source
  -> compare / observe / measure when needed
  -> checkpoint
      -> record understanding, archive, or deepen
      -> choose mature abstraction for next question
      -> if durable value: extract stable source/tests/docs
~~~

四種 feedback loops: inner loop (edit/run/observe), experiment loop (adjust/compare/measure), integration loop (build/test/review), knowledge loop (derive/analyze/document). Graphics research 需要 inner loop 快, 不要讓每個 shader sketch 都先通過正式 review.

Parameter controls、image viewer、debug overlay、pixel inspector、buffer export、frame stepping 都是按需求增加的觀測能力. 一個 Triangle Lab 先能拖動頂點/改參數、顯示 pixel grid、查 coverage/barycentric 就足夠. 若 CLI 或 Notebook 能回答問題, 無需先建立 GUI.

## 11. Engineering: select automation according to evidence

現有 [DEVELOPMENT](../../docs/DEVELOPMENT.md) 已明確區分 learning/experiments/src/tests/docs、branch isolation、generated output. 延伸方向不是更複雜的 DevOps 平台, 而是使必要操作能在 local、CI、coding agent 使用同一個 entry point.

### 11.1 Reference models from real projects

| 參考 | 借鑑 | 個人專案的精簡版本 |
| --- | --- | --- |
| LLVM | focused regression, readable patch, test infrastructure | 每個有代表性 bug 嘗試留下 minimal reproduction |
| Mesa | pre/post-merge, graphics conformance, test environments | small required checks + extended checks when needed |
| Filament | headless backend tests, renderdiff, offline/runtime split | CLI render + image compare + failure artifact |
| Skia | visual test triage | 人工確認預期的 baseline 變化 |
| SwiftShader | software GPU validation | alternate implementations under common contract |
| Falcor / bgfx | rendering experiments, reusable support | isolated samples and optional components |
| sokol / stb | lightweight libraries | select needed infrastructure |
| RenderDoc | observability and replay | inspect actual GPU; instrument own software pipeline only when useful |
| VTK / GStreamer | dataflow, explicit component boundaries | study graph/format ideas without recreating framework |
| pbrt | theory tied to implementation and numerical robustness | derivation, focused reference code and evidence |

這些是 public reading targets 和 design analogies, 不是已審核各專案當前 CI/source 的完整比較結果. 不必移植它們的 service、test farm 或所有 dependencies.

### 11.2 Build and dependency management

目前 formal build 保留既有 makefile/Win32 path. 當有多個 target、dependency、CTest 或 toolchain coordination 的需求時, 考慮 CMake + Ninja + Presets. 先以一個小 experiment 或 build spike 驗證, 而不是同時改 raster algorithm、display backend 與 build system.

CMake targets 可描述 dependency graph; CTest 可集中測試入口; dependency manager (vcpkg/Conan 等) 依需求選擇. 固定版本、記錄授權及重建指令, 注意 clean environment 能否 build. Build reproducibility 不等同 bit-identical binary.

### 11.3 CI and delivery

~~~text
local: incremental build + focused check
pre-merge: clean build + stable core tests
post-merge: broader tests / supported toolchains as useful
manual/nightly: stress / fuzz / extended visual / hardware cases
release: package / smoke test only when delivering artifacts
~~~

先使用現有 Windows compiler/build command 驗證正式 core; Linux headless、Clang ASan/UBSan 等在可執行的 core boundary 形成後再加入. Compiler/platform matrix 按驗證目的選擇, 不取所有 Cartesian product. GPU shader compile success != execution correctness != GPU performance; 後兩者需要適當 runtime/hardware. Hosted CI 不宜直接當受控 performance regression machine.

GitHub Actions 可做 orchestration, 不把 renderer/test logic 寫在 YAML. Cache 只用於加速, artifact 用於保存本次結果. 最小 token permissions、外部 actions 版本/commit 管理及 untrusted code isolation 需要注意. 若日後用 self-hosted runner, 不允許不受信任 PR 任意執行於有私有資料的日常主機.

不需要立即導入 Jenkins、Kubernetes、完整 release automation、CI farm、database/dashboard. Continuous Integration 有直接品質價值; Continuous Delivery 在有分享需求時有價值; Continuous Deployment 對目前 renderer 並非必要.

### 11.4 Test oracles

| Oracle | 例子 |
| --- | --- |
| Analytical | known matrix transform, known sample coverage |
| Property/metamorphic | barycentric sum/reconstruction, integral translation under valid bounds |
| Differential | scalar vs SIMD, own vs mature library under same contract |
| Regression | reduced failing input retained after fix |
| Golden | reviewed image behavior |
| Ground truth | known camera pose |
| Statistical | Monte Carlo error |
| Human review | artistic shader effect |

不是所有 output 都適合 bitwise match. Coverage/primitive ID 等離散行為可有 exact contract; floating outputs 依 precision 使用 abs/relative error 或適當 residual; complex image 需要明確 metrics + review. 不用很大的 image tolerance 掩蓋小區域 coverage bug.

例: shared-edge crack 的最小重現可以是兩個組成矩形的 triangles. 檢查 coverage count (應覆蓋一次), 而非只看最終顏色, 因為 overwrite/depth test 可能隱藏雙重覆蓋. Follow existing edge rule and testing strategy.

Renderdiff 候選流程: scene fixture -> headless output -> compare expected -> PASS/FAIL + actual/expected/diff/log/input. Golden update 必須是明確的 intentional change, 不應讓普通 CI 或 coding agent 自動改 baseline 來消除失敗. Artifact 應保存足夠的 failure context, 不必一開始建立 dashboard.

可區分 FAIL (behavior mismatch)、SKIP (unsupported/irrelevant)、ERROR (infrastructure) 與 documented expected failure. 已知失敗要有可追蹤原因, 不是永久豁免.

### 11.5 Debugging and observability

Software renderer 的價值在於自己能觀察 OS/WS/VS/CS/NDC/SS、coverage、barycentric、interpolation、depth test 等中間值. 先 printf/trace/known-case, 再根據問題加 depth/normal/UV/primitive/overdraw image、selected-pixel inspector、capture/replay. 不記錄每個 fragment 的全部資訊作為預設.

RenderDoc/engine debugger 用於實際 graphics API/engine pipeline; own software renderer 需要自己的最小 instrumentation. 不必重製完整 RenderDoc.

### 11.6 Performance engineering

先確認 candidates 符合同一 correctness contract, 再做 controlled benchmark. 記錄 workload、compiler/flags、CPU/GPU、runtime、warm-up、repetitions、statistics. Profiling/assembly/counters 用於解釋差異, 不能把單次 FPS 視為 architecture conclusion.

可能題目: direct vs incremental edge、float vs fixed-point、AoS/SoA、row/tile layout、scalar/SIMD、single/multi-thread、CPU/GPU upload/readback. 使用 Google Benchmark、Compiler Explorer、perf/Visual Studio Profiler/Tracy 等按需求選擇. 不先建立 continuous benchmarking service.

## 12. Research artifacts, dependency boundaries and recovery

Output = f(source, inputs/assets, environment, configuration, parameters). 重要實驗至少留下:
- 問題、所選 implementation/library version、build/run command.
- Input/fixtures, random seed (若相關), conventions 與實際 parameters.
- Observation、validation/measurement 結果、limitations.
- 可重現的 source revision; 若工作樹未提交, 記錄 patch 或差異.
- Adopt/reject/defer/archive, 下一步是否需轉成 stable contract.

小 fixture 可用 Git, generated binaries/logs/failed diffs 留在 ignored directory; stable golden 需確認用途. 大型 assets/datasets 可外部保存, 記錄來源、版本、hash/授權. 不為暫時 shader sketch 建立 metadata database. 只保留必要的 reproducibility evidence.

文件可用 Markdown, 真有需要時用 Python 產生 figures/tables, Typst/Quarto 做 technical report. 說明哪些是 measured results, 哪些是 hypothesis/illustration. Git commits/tags、minimal regression 與 documented environment 讓回到 known state 更容易. Research catalog 可以先以 notes index 充當, 不先建立知識管理 application.

## 13. Repository placement and AI collaboration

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

AI collaboration: default tutor/reviewer first; 根據題目調整. 核心學習時先保留自行推導、預測、最小實作及 debug 的機會; AI 可協助指出 failure case、檢查 reasoning、提供 source reading path、tests、build/CI、analysis 與 documentation. 已掌握的 mechanism 可由成熟 library 或 AI 協助整合. 若明確要求直接 implementation, 不強迫學習 checkpoint. 不用 AI 大量生成 code 取代原本要學習的核心.

## 14. Reassess original architectural ambitions

原本的 engine skeleton、command queue、UI、software GPU/FPGA 是可研究的方向, 不是所有 experiment 的前置條件.

- Framebuffer ownership: 目前 RenderDevice 介面持有 pointer/pitch/dimensions, Rasterizer 持有 RenderDevice pointer. 先用現有 headless path 或小型 owned target experiment 檢查 ownership, 不必先全面更換 Win32/SDL.
- Projection: 根據命名的 clip-space contract 推導 clipping plane. 不把 w < near 當通用 near-plane rule. Reverse-Z 另作 numerical precision experiment, 浮點 depth 與 integer depth 的效果不能混為一談.
- CommandQueue: representation/record/replay、resource lifetime、producer/consumer、synchronization 是不同問題. 可先使用簡單 vector of commands, 確認 snapshot/reference lifetime; 不因有 double buffer 就假定 thread safety. 固定容量 ring buffer 等具體需求後研究.
- UI: layout/input/draw commands/text/rendering 可分別實驗. 若 UI pass 停用 depth test/write, 不必僅為 overlay 清空 scene depth. 是否共用 command stream 由需求決定.
- Shader/engine: programmable stage contract 值得研究, 但 shader effects 可直接在成熟 GPU environment 探索. Material/Scene/Renderer skeleton 只有對應真實技術壓力才值得長出.
- Math/asset loading: 手刻少量核心機制即可; GLM/Eigen、現成 image/mesh library 是合法候選. 不宣告必須替換 current code, 不把 benchmark 當作已測結果.

這些是 review questions/candidate decisions, 不覆蓋現有 foundations 或指定新 API. 實作前需確認 source 和 contract.

## 15. Trigger-based engineering investment

| 真實需求 | 下一個最小措施 |
| --- | --- |
| 不理解機制或抽象 | focused learning lab / derivation / source investigation |
| 想比較替代方案 | common input + contract + experiment |
| 已重複出現 image/parameter support | extract minimal shared component |
| build 命令不一致 / target 增多 | build spike, CMake Presets or equivalent |
| 核心 behavior 容易 regression | deterministic test, minimal CI |
| 需要自動 rendering verification | headless path, coverage/image comparison |
| 不易定位單一 pixel | targeted trace/inspector |
| shader iteration 慢 | hot reload if justified |
| 需要比較 performance | controlled benchmark and profiler |
| multi-pass resource dependencies 複雜 | focused render graph study |
| 需要重現整幀 | capture/replay |
| 需要實體 GPU validation | appropriate runner/hardware |
| 有分享正式成果的需求 | delivery/package automation |

第一批候選 experiments: Matrix/ownership/GLM comparison, screen-space triangle coverage, image filtering, shader playground, UI layout, camera geometry. 不必同時展開. Formal renderer 的近期 focus 仍由 next_steps 決定; 其他小 experiment 可自由進行. 工程投資應降低下一次研究摩擦, 不是用「基礎設施完整度」衡量進度.

## 16. Decision summary and open questions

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

## 17. Reading map (starting points)

以下是後續 source investigation 的入口, 不代表本次已審核每個 external project's latest source/version:

- [GLM](https://github.com/g-truc/glm) / [Eigen](https://eigen.tuxfamily.org/) / [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines): mathematics, storage, ownership, numerical design.
- [LLVM Testing Guide](https://llvm.org/docs/TestingGuide.html) / [Mesa CI](https://docs.mesa3d.org/ci/): regression and validation.
- [Filament](https://github.com/google/filament) / [renderdiff](https://google.github.io/filament/dup/test_ci_renderdiff.html) / [Skia testing](https://skia.org/docs/dev/testing/): rendering toolchain and visual validation.
- [SwiftShader](https://github.com/google/swiftshader) / [pbrt](https://pbr-book.org/4ed/contents): software GPU, theory to implementation.
- [sokol](https://github.com/floooh/sokol) / [Falcor](https://github.com/NVIDIAGameWorks/Falcor) / [bgfx examples](https://bkaradzic.github.io/bgfx/examples.html): small components and rendering research.
- [Slang](https://shader-slang.org/) / [RenderDoc](https://github.com/baldurk/renderdoc): shader/compiler and graphics observability.
- [OpenCV](https://docs.opencv.org/4.x/) / [VTK](https://book.vtk.org/) / [GStreamer](https://gstreamer.freedesktop.org/documentation/): image processing, camera geometry, dataflow.
- [Unreal RDG](https://dev.epicgames.com/documentation/unreal-engine/render-dependency-graph-in-unreal-engine) / [Unity Manual](https://docs.unity3d.com/Manual/): production rendering architecture and tooling.

## 18. Short conclusion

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
