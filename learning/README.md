# Pixel-Renderer Learning Workspace

保存理解的過程: 完整推導、tutorial、paper reading、historical reasoning、naive examples 與 small labs. 可以很短, 也可以是完整教學; 不要求每次學習都留下文件、測試、branch 或 PR.

## Entry points

| 內容 | 入口 |
| --- | --- |
| Notes and readings | [notes](notes/README.md) |
| C++ theory and implementation | [cpp](cpp/index.html) |
| Software renderer tutorials | [software-renderer](software-renderer/index.html) |

需要新的 topic folder 時再建立, 不預先設計完整 curriculum hierarchy.

## Learning and experiments

以理解為主的內容留在 learning; 以執行、比較、測量或觀察為主的工作可放在 [experiments](../experiments/README.md). 一篇 note 可以包含程式, 一個 experiment 可以包含推導. 不必為分類純度搬動內容.

手刻關鍵機制, 閱讀成熟實作, 依需求使用合適 abstraction. 完成學習後不必繼續維護所有 educational implementations. AI collaboration 依 root [AGENTS](../AGENTS.md), 不強迫固定 lesson template.

Learning material 不是現有 implementation 的證明. 有需要時查閱 source 與 [stable docs](../docs/README.md); 只有形成 durable project rule 時才提取結論. 舊 note 可以保留當時的想法與失敗, 不需要回頭改成最新架構.

學習資料可以和 formal renderer 共存在 main; 需要隔離不同 source state 時才建立 branch. [Development workflow](../docs/DEVELOPMENT.md).
