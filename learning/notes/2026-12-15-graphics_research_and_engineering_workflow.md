# Graphics Research and Engineering Workflow

日期: 2026-12-15

狀態: learning note / design reasoning. 本文保存研究脈絡、候選做法與取捨, 不代表已採用的 architecture decision、現有功能或實測結果. 正式方向見 [PROJECT_MAP](../../docs/PROJECT_MAP.md), workflow 見 [DEVELOPMENT](../../docs/DEVELOPMENT.md).

**Question:** 如何利用成熟工程工具, 以最小必要的成本讓圖形研究可以觀察、驗證、重現與維護?

系列導覽:

- [Visual Computing Research Direction](2026-12-15-visual_computing_research_direction.md)
- [Selective Reimplementation and Progressive Abstraction](2026-12-15-selective_reimplementation_and_progressive_abstraction.md)
- [Unix Philosophy and Composable Graphics Experiments](2026-12-15-unix_philosophy_and_composable_graphics_experiments.md)
- Graphics Research and Engineering Workflow (本文)

## Three development modes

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

## Engineering: select automation according to evidence

現有 [DEVELOPMENT](../../docs/DEVELOPMENT.md) 已明確區分 learning/experiments/src/tests/docs、branch isolation、generated output. 延伸方向不是更複雜的 DevOps 平台, 而是使必要操作能在 local、CI、coding agent 使用同一個 entry point.

### Reference models from real projects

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

### Build and dependency management

目前 formal build 保留既有 makefile/Win32 path. 當有多個 target、dependency、CTest 或 toolchain coordination 的需求時, 考慮 CMake + Ninja + Presets. 先以一個小 experiment 或 build spike 驗證, 而不是同時改 raster algorithm、display backend 與 build system.

CMake targets 可描述 dependency graph; CTest 可集中測試入口; dependency manager (vcpkg/Conan 等) 依需求選擇. 固定版本、記錄授權及重建指令, 注意 clean environment 能否 build. Build reproducibility 不等同 bit-identical binary.

### CI and delivery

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

### Test oracles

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

### Debugging and observability

Software renderer 的價值在於自己能觀察 OS/WS/VS/CS/NDC/SS、coverage、barycentric、interpolation、depth test 等中間值. 先 printf/trace/known-case, 再根據問題加 depth/normal/UV/primitive/overdraw image、selected-pixel inspector、capture/replay. 不記錄每個 fragment 的全部資訊作為預設.

RenderDoc/engine debugger 用於實際 graphics API/engine pipeline; own software renderer 需要自己的最小 instrumentation. 不必重製完整 RenderDoc.

### Performance engineering

先確認 candidates 符合同一 correctness contract, 再做 controlled benchmark. 記錄 workload、compiler/flags、CPU/GPU、runtime、warm-up、repetitions、statistics. Profiling/assembly/counters 用於解釋差異, 不能把單次 FPS 視為 architecture conclusion.

可能題目: direct vs incremental edge、float vs fixed-point、AoS/SoA、row/tile layout、scalar/SIMD、single/multi-thread、CPU/GPU upload/readback. 使用 Google Benchmark、Compiler Explorer、perf/Visual Studio Profiler/Tracy 等按需求選擇. 不先建立 continuous benchmarking service.

## Research artifacts, dependency boundaries and recovery

Output = f(source, inputs/assets, environment, configuration, parameters). 重要實驗至少留下:
- 問題、所選 implementation/library version、build/run command.
- Input/fixtures, random seed (若相關), conventions 與實際 parameters.
- Observation、validation/measurement 結果、limitations.
- 可重現的 source revision; 若工作樹未提交, 記錄 patch 或差異.
- Adopt/reject/defer/archive, 下一步是否需轉成 stable contract.

小 fixture 可用 Git, generated binaries/logs/failed diffs 留在 ignored directory; stable golden 需確認用途. 大型 assets/datasets 可外部保存, 記錄來源、版本、hash/授權. 不為暫時 shader sketch 建立 metadata database. 只保留必要的 reproducibility evidence.

文件可用 Markdown, 真有需要時用 Python 產生 figures/tables, Typst/Quarto 做 technical report. 說明哪些是 measured results, 哪些是 hypothesis/illustration. Git commits/tags、minimal regression 與 documented environment 讓回到 known state 更容易. Research catalog 可以先以 notes index 充當, 不先建立知識管理 application.

## Minimal workflow example: triangle coverage

~~~text
question: shared edge coverage
  -> define sample positions / edge rule from current foundations
  -> minimal two-triangle case
  -> compute coverage count and expected result
  -> local deterministic test
  -> if stable behavior: keep regression in tests/
  -> when automated build exists: invoke same test from CI
  -> on failure: retain input, actual/expected mask and logs
~~~

這個例子不要求先建立 image comparison service. 效能研究可在正確性穩定後加 benchmark; shader/CV/UI 的 oracle 則由各自問題決定. Local 與 CI 應盡可能使用相同 entry point, 不把核心測試邏輯複製到 workflow YAML.

## Decision boundaries

現行 makefile 與 formal renderer roadmap 保留. CMake/Presets、CTest、CI matrix、headless renderdiff、GPU runner、continuous benchmark 都是有需求時評估的候選, 不是目前必須完成的階段. 先驗證小型 build/test spike, 再依實際 dependency 與 toolchain 決定是否納入 formal build. 如需 release, 另確認 runtime dependencies、package smoke test、版本與交付方式.

## Trigger-based engineering investment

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

## Reading map

以下是後續查閱與驗證的入口, 非本次對最新 external source/CI 的完整審核.

- [LLVM Testing Guide](https://llvm.org/docs/TestingGuide.html) / [Mesa CI](https://docs.mesa3d.org/ci/): regression and validation.
- [Filament](https://github.com/google/filament) / [renderdiff](https://google.github.io/filament/dup/test_ci_renderdiff.html) / [Skia testing](https://skia.org/docs/dev/testing/): rendering toolchain and visual validation.
- [SwiftShader](https://github.com/google/swiftshader) / [pbrt](https://pbr-book.org/4ed/contents): software GPU, theory to implementation.
- [sokol](https://github.com/floooh/sokol) / [Falcor](https://github.com/NVIDIAGameWorks/Falcor) / [bgfx examples](https://bkaradzic.github.io/bgfx/examples.html): small components and rendering research.
- [Slang](https://shader-slang.org/) / [RenderDoc](https://github.com/baldurk/renderdoc): shader/compiler and graphics observability.

## Conclusion

Engineering workflow 應保護穩定成果, 並縮短下一次研究的 feedback loop. Exploration 不需 production gate; experiment 保留適當 evidence; stable component 才承擔正式 build/test/review 與 maintenance. 不為了流程完整度而開發 infrastructure.
