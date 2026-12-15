# Pixel-Renderer Experiments

用來快速嘗試 algorithm、shader、UI、CV、architecture、build tools 或觀察現有 renderer 行為. 可以不完整、失敗或獨立於 formal renderer; 不需要預先建立 framework.

## Start small

```text
experiments/
  matrix.cpp            single-file trial
  triangle-coverage/    grow into a folder when useful
    main.cpp
    README.md           optional short run instructions / observations
```

單一檔案可以直接編譯; 多檔案或需要重複執行時再增加 local Makefile/CMakeLists.txt. 不需要 README、test harness、CI、issue 或 PR 才能開始. 若值得重現, 記錄 question、input、run command、observations/conclusion 即可; 效能比較再補環境與測量條件.

## Build and dependency boundaries

- Self-contained code or external tools are welcome. An experiment may also include selected `src/` headers and link the needed translation units.
- Formal `src/` must not depend on learning, experiments or tests. The root build must not automatically compile them. Do not include .cpp files as headers.
- Generated executables, traces, benchmark dumps and failed diffs belong under an ignored output directory such as `build/experiments/`; keep intentional input fixtures when useful.
- Avoid a shared experiment framework until real repeated use cases justify extracting a small capability.

For example, a headless raster probe can link `src/core/render_device.cpp` and `src/render/rasterizer.cpp` with its own driver and CPU buffer, without linking the Win32 application. Verify source and contracts when using this path.

## Keep what is useful

Incomplete independent experiments can live on main. Use a temporary branch/worktree only when incompatible formal source changes, risk, concurrent work or review requires isolation. See [development](../docs/DEVELOPMENT.md).

An experiment may remain an experiment, be archived or discarded, or lead to selected source, stable tests or a durable decision in docs. No mandatory promotion. Full reasoning may remain alongside the code or in [learning](../learning/README.md). A candidate is not automatically an adopted implementation.
