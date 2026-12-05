# Agentic Geometric Perception

- **分類**：電腦視覺 / Agentic 幾何感知（研究：讓 coding agent 針對每個輸入寫程式、組合現有 3D 感知方法）
- **論文**：[arXiv 2612.06322](https://arxiv.org/abs/2612.06322)（[Hugging Face Papers](https://huggingface.co/papers/2612.06322)）
- **專案頁**：https://agentic-geometric-perception.github.io

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：
>
> - arXiv v1 於 2026-12-03 提交，論文頁授權為 CC BY 4.0（指論文本身，不是程式碼）。
> - 作者 16 位：Seokju Cho、Chan Hee Song、Abhishek Badki、Hang Su、Bowen Wen、Ryo Hachiuma、Byung-Kwan Lee、Siyi Chen、Valts Blukis、Chiao-An Yang、Sifei Liu、Stan Birchfield、Jan Kautz、Seungryong Kim、Yu-Chiang Frank Wang、Min-Hung Chen。所屬機構為 NVIDIA、密西根大學、普渡大學與 KAIST，與 [SpatialClaw](../01-機器人與具身智慧/SpatialClaw.md) 大致是同一團隊，論文也把 SpatialClaw 列為相關研究。
> - 論文頁與 arXiv 頁都沒有程式碼連結，也沒有說會釋出程式或權重（截至 2026-12-06）。

## 概述

一般的幾何感知方法（相機位姿、深度、點追蹤等）都是固定的推論管線：不管輸入是什麼，都跑同一套模型。這篇論文改讓 **coding agent**（例如 Claude Code、Codex）**針對每一筆輸入寫一支專屬程式**：把現有的 3D 感知方法當工具呼叫，檢查中間結果，換策略再試，最後輸出答案。作者稱之為逐樣本的「程式搜尋」（program search）。

作者在 12 種幾何感知任務上評測（相機位姿、點追蹤、人體與手部姿態、深度、立體／光流、新視角合成等）。他們報告在 16 個評測設定中，有 15 個勝過現有最強方法，最多提升 5.8 倍；以 Claude Opus 5.5 當 agent 時 16 個全勝。

## 核心功能／特色

- **不需針對任務訓練**：所有任務共用一套精簡的 harness，agent 自己決定要呼叫哪些工具、怎麼組合。
- **逐樣本策略**：作者的分析顯示，提升主要來自「針對每個樣本設計的策略」，而不只是從現有方法的輸出中挑一個最好的。
- **四種 agent 配置**（都用最高推理強度）：
  - Codex + GPT-6 Astra
  - Claude Code + Claude Opus 5.5
  - Antigravity CLI + Gemini 4 Argon
  - Kimi Code + Kimi K3.1（16 個設定中只贏 5 個）
- **提供給 agent 的工具**：

  | 用途 | 工具 |
  |---|---|
  | 相機位姿、內參、深度 | VGGT-Omega |
  | 公制深度 | MoGe-3 |
  | 2D 點追蹤 | CoTracker3、AllTracker |
  | 視覺里程計 | DPV-SLAM |
  | 立體深度 | FoundationStereo |
  | 光流 | SEA-RAFT（僅光流任務） |
  | 分割 | SAM 3 |
  | 人體網格 | SAM 3D Body |
  | 手部關鍵點 | MediaPipe hand landmarker |
  | 特徵匹配 | LightGlue |
  | 焦距與重力方向 | GeoCalib |
  | 其他 | COLMAP、headless Blender |

## 技術架構或運作原理

- 每個樣本在一個容器裡跑：1 張 H100（80 GB）、14 個 CPU 核心、150 GB 記憶體，**不能上網、也關掉網路搜尋**。
- 時間上限：圖片與圖片對任務 60 分鐘、影片 90 分鐘、人體動作與新視角合成 180 分鐘。
- agent 在容器裡寫程式、呼叫上表的工具、檢查輸出，再決定下一步，最後交出該任務格式的結果。

## 安裝與使用方式

資料不足：目前沒有公開程式碼或 harness，只能讀論文與專案頁。

想自己試這個思路，可以參考論文附錄的工具清單與時間限制，在自己的 coding agent 環境裡裝好這些感知方法，再讓 agent 針對單筆輸入寫程式。

## 適用情境

- 研究「coding agent + 現有感知模型」能否超越固定管線，或比較不同 agent／模型的幾何推理能力。
- 準確度比速度重要的離線任務，例如要替少量關鍵影片算出高品質的相機軌跡或內參。
- 設計自己的感知 agent 時，參考它挑了哪些工具、怎麼限制時間與環境。

## 授權與成本

- 論文：CC BY 4.0。程式碼：未釋出，授權資料不足。
- 各工具模型的授權各不相同，自行重現時要逐一確認。
- **成本很高**：每個樣本要幾分鐘到幾十分鐘，前饋式方法只要幾秒。論文 Table S2 的中位數（GPT-6 Astra／Claude Opus 5.5）：

  | 任務 | GPT-6 Astra | Claude Opus 5.5 |
  |---|---|---|
  | 相對旋轉 | 7 分鐘 | 9 分鐘 |
  | 相機內參 | 43 分鐘 | 33 分鐘 |
  | 視覺里程計 | 35 分鐘 | 51 分鐘 |
  | 人體動作 | 24 分鐘 | 52 分鐘 |

  GPT-6 Astra 每個樣本用掉 0.7M～8.7M token。

## 限制與注意事項

- 沒有程式碼，目前無法直接使用或重現。
- 太慢太貴，不適合即時或大量資料；即時重建請看同資料夾的 LingBot-Map。
- 效果高度依賴 agent 背後的模型：同一套 harness，Opus 5.5 全勝，Kimi K3.1 只贏 5／16。
- 論文沒有獨立的限制章節。附錄列出 5 個失敗案例（agent 最後的輸出比工具的第一次輸出還差），並指出當 agent 拿不到能可靠分辨哪個假設正確的證據時，程式搜尋就比較沒效。
- 成績都是作者自行報告；本條目根據 arXiv 頁與論文 HTML 整理，附錄的部分表格只讀了摘要。

## 相關工具

- [SpatialClaw](../01-機器人與具身智慧/SpatialClaw.md)：同團隊，讓 VLM 在 Jupyter kernel 裡寫程式回答空間問題（有釋出程式碼）。
- 同資料夾：LingBot-Map（前饋式串流 3D 重建）、Kornia（可微分幾何視覺）。
- 工具本身：VGGT、MoGe、CoTracker、SAM 3、LightGlue、COLMAP。

## 資料來源

- https://arxiv.org/abs/2612.06322
- https://arxiv.org/html/2612.06322
- https://huggingface.co/papers/2612.06322
