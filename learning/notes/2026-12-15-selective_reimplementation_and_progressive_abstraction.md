# Selective Reimplementation and Progressive Abstraction

日期: 2026-12-15

狀態: learning note / design reasoning. 本文保存研究脈絡、候選做法與取捨, 不代表已採用的 architecture decision、現有功能或實測結果. 正式方向見 [PROJECT_MAP](../../docs/PROJECT_MAP.md), workflow 見 [DEVELOPMENT](../../docs/DEVELOPMENT.md).

**Question:** 如何透過選擇性手刻建立深度理解, 同時避免永久維護已經有成熟解法的基礎設施?

系列導覽:

- [Visual Computing Research Direction](2026-12-15-visual_computing_research_direction.md)
- Selective Reimplementation and Progressive Abstraction (本文)
- [Unix Philosophy and Composable Graphics Experiments](2026-12-15-unix_philosophy_and_composable_graphics_experiments.md)
- [Graphics Research and Engineering Workflow](2026-12-15-graphics_research_and_engineering_workflow.md)

## Learning philosophy: understanding is not implementation coverage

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

### Selective Reimplementation

優先手刻能直接暴露研究問題的最小機制. 如果研究 rasterization, 不需要先寫完整 matrix library、PNG decoder、window framework. 如果研究 allocator, 可以用獨立 bump allocator 或 dynamic array 實驗, 不必讓整個 renderer 改用自己的 allocator.

第三方 library 的價值不只在速度, 還包括介面完整性、已知測試、相容性、互通性與維護成本. 成熟 library 並不保證在每個 workload 下最快或正確. 需要比較實際 contract、環境與使用方式.

### Progressive Abstraction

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

### Learning Exit Criteria

在開始較深的手刻前, 先問「完成後希望自己能解釋或做到什麼?」. 可依主題選擇:

- 解釋基本定義、運算、假設與失敗案例.
- 不依賴現成答案重建最小實作.
- 解釋 data representation、ownership、lifetime 與執行成本.
- 預測一個小輸入的結果, 用 analytical test 或實驗確認.
- 閱讀至少一個相關成熟實作的關鍵路徑, 說明它為何不同.
- 能正確使用選定 abstraction, 知道何時不能直接使用或必須回到下層.

這些是依問題選擇的 checkpoint, 不是強制流程或考核表. 如果研究重心已經改變, 記下尚未深入的問題即可; 不要為了完成所有 exit criteria 而重製整套 library.

## Learning depth is adjustable

| Level | 能力 | Matrix example |
| --- | --- | --- |
| Use | 正確使用 contract | glm::mat4 |
| Understand | 解釋語意與限制 | matrix represents a linear map |
| Derive | 從定義推導 | composition and multiplication |
| Implement | 重建最小核心 | fixed-size matrix, multiplication |
| Investigate | 比較 source / performance / design | GLM storage, SIMD, compiler output |
| Extend | 針對真實問題提出改良 | specialized transform or instrumented reference |

這是能力描述, 不是必須依序完成的課綱. 今天只需使用 image decoder, 明天若研究 compression 才深入; 今天研究 rasterization 時先使用 GLM, 日後仍可回來深入 numerical method.

## Concrete case: Matrix, C++ resources and GLM

Matrix 是很好的跨層實驗: Linear Algebra、C++ object model、memory layout、ownership、compiler optimization、CPU architecture 和 graphics transform 可以在同一個小題目中連結.

### Mathematical representation

選定 domain/codomain basis 後, linear map T: V -> W 可用 matrix A 表示: [T(v)] = A[v]. 若 S: W -> U 由 B 表示, 則 S ∘ T 的 matrix 是 BA. 因此 C[i,j] = Σ A[i,k] B[k,j] 是 linear-map composition 的座標運算, 而不是任意定義的二維陣列乘法.

先推導 matrix-vector 和 matrix-matrix multiplication, 再延伸 translation、rotation、homogeneous coordinates、projection、normal transform. 對 orthogonal R, R⁻¹ = Rᵀ; 利用問題結構有時比通用 inverse 更合適.

### Fixed-size object

~~~cpp
struct Mat4 {
    float m[4][4];
};
~~~

這個 representation 可以研究 value semantics、array layout、alignment、reference、const、return by value、copy elision 與 ABI. 假設 float 為 4 bytes, 元素 payload 共 64 bytes. m[i][j] 的 row-major offset 是 4i+j 個元素. sizeof(Mat4) 與 alignof(Mat4) 應在實際環境檢查.

Fixed-size matrix 不需要為元素額外配置 heap buffer, 也不表示物件一定在 stack; storage duration 和內部 representation 是不同問題.

### Dynamic ownership: deliberate failure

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

### Investigate GLM, rather than clone GLM

GLM 是 graphics mathematics 的合適候選, 不是所有 numerical linear algebra 的最佳解. 研究固定尺寸 matrix 時, 可從 type_mat4x4.hpp / .inl、vec4 representation、matrix_transform、alignment configuration、tests 出發, 對照選定版本的 source.

要追問:

- 為什麼 fixed-size matrix 能以 inline column vectors 表示而不需要 owning pointer?
- operator[] 的索引語意為何? 如何和自己的 m[row][column] 對應?
- Matrix storage order 與 row/column-vector algebra convention 為什麼是兩個問題?
- Mv = x*c0 + y*c1 + z*c2 + w*c3 的 column linear combination 如何對應 implementation?
- Packed/aligned types、compiler flags、SIMD 有何條件? 哪些運算根本沒有走 SIMD?
- GLM 的 clip/depth/handedness 設定如何與 project conventions 對接?

GLM 的實際 performance 要測量, 不應只憑 library 名稱推定它一定更快. 固定 4x4 graphics transform 和大型 dynamic GEMM 也不是同一個 optimization problem. 一般 matrix decomposition、least squares、SVD 可以另外研究 Eigen、BLAS/LAPACK、SciPy.

### Compare and move on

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

## Implementation roles and lifecycle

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

## Build, study, reuse, compare

| 主題 | 有價值的最小手刻 | 成熟實作研究 / 實際使用 |
| --- | --- | --- |
| Dynamic storage | resize, copy/move, lifetime | STL vector |
| Graphics math | Vec/Mat, transform, projection | GLM |
| Numerical methods | Gaussian elimination, residual | Eigen, LAPACK |
| Rasterization | DDA, Bresenham, coverage, interpolation | Mesa, SwiftShader, GPU API |
| UI | layout, input, draw commands | microui, libiui, Yoga, Slate |
| Text | glyph bitmap, atlas, blending | FreeType, HarfBuzz |
| Image processing | convolution, Sobel, sampling | OpenCV, NumPy |
| GPU | reduction, scan, resource lifetime | native GPU API, shader compiler |
| Shader compilation | AST / simple IR if relevant | LLVM, DXC, Slang |
| Render architecture | dependency graph, record/replay | Filament, Unreal, Falcor |

選擇依當前 learning goal, 不是要求每列都研究完. 成熟工具可作為 tool、comparison target、source-reading material、research object. Differential testing 必須使用同一語意/輸入, 並搭配獨立的 analytical case, 不將 library 當作絕對 oracle.

## AI collaboration

default tutor/reviewer first; 根據題目調整. 核心學習時先保留自行推導、預測、最小實作及 debug 的機會; AI 可協助指出 failure case、檢查 reasoning、提供 source reading path、tests、build/CI、analysis 與 documentation. 已掌握的 mechanism 可由成熟 library 或 AI 協助整合. 若明確要求直接 implementation, 不強迫學習 checkpoint. 不用 AI 大量生成 code 取代原本要學習的核心.

## Reading map

以下是後續查閱與驗證的入口, 非本次對最新 external source/CI 的完整審核.

- [GLM](https://github.com/g-truc/glm) / [Eigen](https://eigen.tuxfamily.org/) / [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines): mathematics, storage, ownership, numerical design.
- [LLVM Testing Guide](https://llvm.org/docs/TestingGuide.html) / [Mesa CI](https://docs.mesa3d.org/ci/): regression and validation.
- [SwiftShader](https://github.com/google/swiftshader) / [pbrt](https://pbr-book.org/4ed/contents): software GPU, theory to implementation.
- [Slang](https://shader-slang.org/) / [RenderDoc](https://github.com/baldurk/renderdoc): shader/compiler and graphics observability.

## Conclusion

手刻是理解的手段, 不是長期依賴的義務. 學習完成後可採用成熟 abstraction 並轉向新問題; educational code 可留作教材, 只有經驗證且仍有價值的 reference 或 practical code 才需繼續維護.
