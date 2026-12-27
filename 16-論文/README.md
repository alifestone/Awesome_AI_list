# 📄 論文（Paper）

值得讀的 AI 研究論文，依研究領域分組。每個條目說明論文解決什麼問題、方法、成績與限制，並附上程式碼、demo 等可以動手的資源。較早收錄的研究仍放在各用途分類，例如機器人類的 [ARC](../01-機器人與具身智慧/ARC.md)、[SpatialClaw](../01-機器人與具身智慧/SpatialClaw.md)，以及電腦視覺類的 [Agentic Geometric Perception](../15-電腦視覺/Agentic-Geometric-Perception.md)。

## 機器人與具身智慧

### [MimicNow](MimicNow.md)

UC Berkeley 與 University of Chicago（Pieter Abbeel 等，arXiv 2612.39768，2026-12）的人形機器人動作追蹤研究：一張 RTX 5090 訓練 15 分鐘，一個策略就能在模擬中追蹤 129,514 段 BONES-SEED 動作且零失敗（10 次訓練皆達成），並零樣本部署到實體 Unitree G1。關鍵是用世界模型快速找出還會失敗的動作，並避開世界模型在肢體碰撞附近不可靠的區域。程式碼 Apache-2.0，附 checkpoint 與瀏覽器 demo。⚠️ 成績為作者自報；15 分鐘不含資料準備與約 8 分鐘的編譯快取；訓練資料限非商業學術或年營收低於 100 萬美元的公司；沒有實機部署程式。

可以做到：
- 在瀏覽器裡直接看策略控制 G1、推它、調摩擦力，不用安裝。
- 用單張高階消費級顯卡訓練自己的 G1 全身動作追蹤器。
- 參考它如何用不完美的世界模型做篩檢與策略更新。

## 怎麼挑

- 想了解或訓練**人形機器人的全身動作追蹤**：MimicNow。要**生成**動作而不是追蹤動作，見機器人類的 [MotionBricks](../01-機器人與具身智慧/MotionBricks.md)。
- 想找**讀論文的工具**：見學習資源類的 [PaperRead](../12-學習資源/PaperRead.md)。
