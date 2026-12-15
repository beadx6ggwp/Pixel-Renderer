# Pixel-Renderer Architecture

Last updated: 2026-12-15

本文件區分 current source、已建立的技術規約與 candidate architecture. 不將未來架構推演當作已實作或必須採用的 API.

## 1. Current Snapshot

截至本次文件調整, 正式 source 仍為 Win32 CPU software renderer prototype. 實際狀態以 source/git 為準.

```text
Application
  owns ScreenManager, RenderDevice, Rasterizer
  controls frame loop

ScreenManager
  owns Win32 window, input, DIBSection
  presents by BitBlt

RenderDevice
  borrows framebuffer pointer + dimensions + pitch
  Clear(), SetPixel()

Rasterizer
  borrows RenderDevice
  DrawLine(), DrawTriangle()
```

現行資料流: demo -> Rasterizer -> RenderDevice -> DIBSection -> BitBlt. `RenderDevice` 和 `Rasterizer` 可由 headless driver 連結選定 translation units 並使用呼叫端提供的 CPU buffer. 不必先建立新的 DisplayBackend 才開始這類實驗. 本次文件調整未執行 build/runtime tests.

## 2. Current contracts and direction

- 正式 CPU rasterization 不交由 GPU Graphics API 代做. Wider research 可以獨立使用其他工具.
- [Rendering conventions](foundations/rendering_conventions.md), [edge rules](foundations/rasterization_edge_rules.md), [interpolation contract](foundations/interpolation_contract.md) 定義目標行為; 實作未達到時明確指出差距.
- [Raster baseline](roadmap/next_steps.md) 是近期建議的 formal source slice; [testing strategy](verification/testing_strategy.md) 保存驗證方向.
- 保留現有 Win32 路徑, 除非刻意改變其 lifetime 或 presentation contract. 清楚區分 owner、borrower、renderer 和 presentation.

## 3. Candidate architecture

以下是既有設計方向與研究候選, 不是新架構決策. 詳細規約仍以 foundations、對應 design docs 和已採納的 ADR 為準.

| 技術壓力 | 候選方向 |
| --- | --- |
| Framebuffer/depth ownership | 讓 owned Framebuffer 管理 color/depth storage, RenderDevice 負責寫入, presentation 讀取結果 |
| Platform separation | Win32/SDL presentation boundary, optional headless path |
| Transform and shader data | Vec/Mat or mature math library, named coordinate boundary, VertexInput/Output, FragmentInput, shader contract |
| Scene-level rendering | View/Camera/Scene/Material/Renderer when useful |
| Recording and parallel work | Command representation, replay, frontend/backend, resource lifetime and synchronization |
| Debug tooling | Small numeric traces, visual modes, optional UI and capture |
| Alternate implementations | Software GPU/SIMD/hardware reference or Engine Mirror experiments |

可能的長期資料流:

```text
Application -> optional Renderer frontend -> optional command stream
            -> software raster core -> render target -> presentation
```

不要因為 diagram 有一層就建立相應 class. 依實際 problem 研究, 使用最小 interface, 保留 ownership/representation/transfer costs. 獨立 experiment 可以完全不使用正式 renderer. 不要求統一 application lifecycle 或 backend hierarchy.

## 4. Detailed designs

按需查閱 [architecture topics](architecture/), [ADR](adr/) 與 [composable experiment research note](../learning/notes/2026-12-15-unix_philosophy_and_composable_graphics_experiments.md). 具體 migration、依賴選型與 build/CI 留待獨立工作決定.

[先前完整 Technical Target Architecture](https://github.com/beadx6ggwp/Pixel-Renderer/blob/0284e07c864eb5651f120bce9e13d079aca2872a/docs/ARCHITECTURE.md) 保留短中長期 module sketches、candidate interfaces、debug、shader 與 command queue 的完整推演. 不必逐項完成; 新的正式決策才更新本文件或對應 detailed design.
