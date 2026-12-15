# Everyday Workspace Usage: 從研究問題出發

日期: 2026-12-16

這篇是 [Project Map](../../docs/PROJECT_MAP.md) 與 [Development Workflow](../../docs/DEVELOPMENT.md) 的實際使用例子, 不是新增的開發規範、必讀文件或固定流程. 背景是專案仍在初期, 希望保留足夠的研究自由度, 不讓文件、Git 或基礎設施成為動手前的負擔.

## 1. 三個互補的角色

Pixel-Renderer 同時提供:

- Software Renderer: 從第一原理研究 CPU rasterization 與 rendering pipeline 的正式主幹.
- Research Workspace: 獨立探索 math、C++、graphics、GPU shader、UI、CV 或 production engine.
- Knowledge Base: 保存有價值的推導、source investigation、失敗經驗與技術決策.

三者相互支援, 不需要每個題目都同時使用三者. 也可以在外部工具或獨立 repository 中探索, 只將有價值的結論帶回來.

## 2. 今天想做什麼, 就從哪裡開始

| 當前問題 | 可以直接開始的位置 |
| --- | --- |
| 理解一個數學或系統概念 | learning/、紙筆、Notebook 或相關 source |
| 嘗試一段演算法、shader 或 CV | experiments/ 或現成的外部工具 |
| 改善現有 renderer | src/ 中相關的少量程式碼 |
| 保存研究結論 | 原 experiment 的簡短 README 或 learning/notes/ |
| 保護一個已確認的重要行為 | tests/ (有實際測試時才建立) |
| 記錄正式技術規約或決策 | docs/ 中擁有該規約的文件 |

不用先建立 issue、branch、README、test harness 或完整 plan. 分類有重疊時選最方便的地方即可. 不要求一個題目經過所有目錄, 也不需要每個 experiment 都升格為正式 source.

## 3. 具體使用情境

### A. Matrix / C++ Ownership

先建立一個 experiments/matrix.cpp, 或直接在現有學習程式中測試:

~~~cpp
struct Mat4 {
    float elements[4][4];
};
~~~

從 fixed-size representation、indexing、value semantics 深入到 dynamic allocation、copy/move、RAII, 再帶著問題閱讀 GLM 的實作. 只有需要比較或研究效能時才加入測試、benchmark 或新的 build target. 若內容增加, 再拆成 matrix/ 目錄. 掌握核心知識後, 實際 renderer 可以使用成熟 library; 不需要長期維護完整的自製 Matrix API.

### B. Software rasterizer

研究 Edge Function 時, 直接閱讀相關 foundations 與 src/render/rasterizer.cpp. 可以在獨立 driver 中比較 coverage, 也可以小幅修改正式實作. 用已知 triangle、coverage mask 或簡單畫面檢查預期行為. 當某個 contract 已建立且需要持續維護時, 保留 regression test.

近期 screen-space raster baseline 仍是有價值的 renderer 方向, 但不是其他學習的前置資格.

### C. Shader / UI / CV / Engine

例如 experiments/shader-noise/noise.glsl、experiments/ui-layout/、experiments/camera-projection/ 都是可選的未來實驗位置, 並非目前已存在的功能.

可以直接用 shader playground、Unity、Unreal、OpenCV、Python 等研究問題, 不必經過 CPU renderer. 不同實驗可以使用不同語言、dependencies 與 execution model. Engine Mirror 只在比較有價值時採用.

### D. 自然形成共用能力

~~~text
Triangle experiment   Image filter experiment   UI layout experiment
          |                     |                       |
          +---- optional image display / parameters / debug ----+
~~~

共用支援能力不代表共用核心演算法. 先使用合適的現成工具或各自的小程式, 等真實的重複需求出現再抽取組件. 可以採用 SDL、ImGui、GLM、OpenCV 等候選 library, 但此處不決定 dependency migration. 明確保留 CPU/GPU resource、ownership、format、stride 與 lifetime 等成本和語意.

## 4. 工程投入隨成果成熟, 不是固定階段

| 情況 | 足夠的支援 |
| --- | --- |
| 臨時探索 | 一段 code、直接編譯或外部工具; 可以丟棄 |
| 值得保存 | 保存 source 或幾行 observations |
| 要比較或重現 | input、run command、method、result; 依需求保留環境與測量條件 |
| 要長期使用 | 明確 contract、dependencies、適當 tests |
| 反覆建置或驗證有摩擦 | 評估 build target、CI、renderdiff 等自動化 |

這些不是 maturity gates. 有價值的負面結果可以只保留筆記; 不值得保存的探索可以直接結束.

## 5. Git 用來保存與隔離, 不用來分類知識

重新開啟本機 project 時, 先檢查 working tree 與 branch. 若要同步 main, 在確認既有修改與 branch 狀態後再切換及 pull:

~~~bash
git status --short --branch
git switch main
git pull --ff-only
~~~

日常小型工作不必建立 branch. 想保存成果時, 檢查 diff、stage selected files、commit; 需要同步或備份時 push. 有不相容方案、較大重構、同時工作或審閱需求時, 再使用 temporary branch、worktree 或 PR. 完成整合且確認沒有遺漏 work 後, 可以清理 branch. 不因 notes 或 experiments 的分類建立永久 branches. 具體 Git 權限與操作仍以 [AGENTS](../../AGENTS.md) 和 [Development Workflow](../../docs/DEVELOPMENT.md) 為準.

## 6. 與 AI 協作的實際方式

可以直接描述當下目標, 不需要另建 Agent、mode config 或固定 prompt template:

| 目標 | 示例 |
| --- | --- |
| Tutor | 我想自己推導 Edge Function, 先不要給完整實作 |
| Researcher | 帶我閱讀 GLM 的 representation 與 matrix multiplication |
| Reviewer | 檢查這個 class 的 ownership 和 lifetime |
| Debugger | 找出兩個 triangle 重複覆蓋的原因 |
| Implementer | 這個原理已理解, 協助整合選定方案 |
| Integrator | 建立符合目前 source 的最小測試入口 |
| Documentation | 保存這次有價值的研究結論 |

依問題讀取必要 context, 不要求每次重新閱讀所有 project docs. AI 不應將學習目標替換成大量生成 code, 也不應在明確要求 implementation 時強制增加教學流程.

## 7. 遇到摩擦時才改善工具

| 實際摩擦 | 可選措施 |
| --- | --- |
| 重複輸入 compile command | Makefile / CMake |
| 多個實驗重複連結 source | library target |
| 既有行為容易 regression | deterministic test |
| Memory / lifetime 難以定位 | sanitizer / debugger |
| 每次整合都重複手動驗證 | CI |
| 不易比較渲染輸出 | image diff / debug buffer |
| 需要效能比較 | benchmark / profiler |
| 重複建立互動介面 | 既有 viewer / UI library 或小型共用組件 |

工具可以提早使用, 若它能降低成本; 不需要為了維持輕量而刻意拒絕成熟工具. 上表是導入理由與候選, 不是現有 capability 或必須完成的 checklist.

## 8. 日常守則

~~~text
想到問題 -> 直接研究 -> 理解 / 觀察 / 比較
                             |
               discard / keep notes / keep experiment
                             |
               有維護價值才整合 source / tests / docs
~~~

Start small, explore freely, keep useful results, compose when needed, engineer when worthwhile.

不需要為了這篇紀錄再建立一套新的管理體系. 它只是提醒未來的自己如何開始工作. 詳細研究思想見 [四篇研究紀錄](README.md), 正式操作規則仍以現有文件為準.
