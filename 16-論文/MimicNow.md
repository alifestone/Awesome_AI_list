# MimicNow

- **分類**：論文 / 機器人與具身智慧（人形機器人全身動作追蹤）
- **論文**：https://arxiv.org/abs/2612.39768 （v1，2026-12-23，cs.RO，CC BY 4.0）
- **專案頁**：https://mimicnow.github.io
- **線上 demo**：https://mimicnow.github.io/demo/
- **程式碼**：https://github.com/wangyenjen/MimicNow

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：論文全名「MimicNow: Full-Coverage, Large-Scale Motion Tracking in Minutes via World-Model Curricula」，作者 Yen-Jen Wang、Shuying Deng、Haozhe Jiang、S. Shankar Sastry、Haozhi Qi、Pieter Abbeel（UC Berkeley、University of Chicago）。程式碼與 10 個 checkpoint 已公開（2026-12-27 查詢約 292 星）。成績皆為作者自行報告，本清單只做靜態檢查，沒有實際訓練或執行。

## 概述

MimicNow 訓練一個「動作追蹤」策略：給一段參考動作，讓 Unitree G1 人形機器人（29 自由度）用全身照著做。論文的主張是**在一張 RTX 5090 上訓練 15 分鐘，就能在模擬中追蹤 129,514 段 BONES-SEED 動作且零失敗**，10 次訓練（10 個 seed）全部達成；同一個策略也零樣本部署到實體 G1。

過去的方法不是很貴，就是差一點：SONIC 用 128 張 GPU 跑一週；SuperMimic 用 2 張 H100 跑 9.8 小時（19.6 GPU 小時）達到零失敗；其他 15 分鐘等級的方法平均仍有 18～496 段失敗。

## 核心功能／特色

- **世界模型導引的課程（curriculum）**：每次訓練失敗的動作都不同，無法事先列出。MimicNow 用學到的世界模型篩檢整個動作庫，一輪約 29 秒（物理模擬要約 314 秒），再用 Thompson sampling 決定優先練哪些。第一輪篩檢抓到 97% 的真實失敗。
- **可靠區域屏障（reliable-region barrier）**：世界模型在肢體快要互相碰撞時不準，想像中腿可以穿過另一條腿。屏障依機器人的碰撞幾何，在接觸前就懲罰太近的距離（雙腿間 5 cm，其他部位 1 cm）。拿掉它，平均失敗數從 0 變 17.2 段。
- **carried-state reset**：從動作中段開始練時，沿用先前跑到那裡的實際狀態，保留累積的漂移，而不是重置成完美姿勢。
- **精確的左右鏡射等變性**：鏡像輸入保證得到鏡像動作。
- **瀏覽器 demo**：策略以 JavaScript 執行，物理用 MuJoCo WebAssembly，全在本機跑（約下載 23 MB）；可換動作、推機器人、調摩擦力。

### 論文成績（作者自評）

| 方法 | GPU 小時 | 平均失敗數（129,514 段） | 平均標準化 return |
|---|---|---|---|
| SuperMimic（2×H100，9.8 小時） | 19.6 | 0 | 0.964 |
| SuperMimic（15 分鐘） | 0.25 | 495.8 | 0.896 |
| ∇PO（15 分鐘） | 0.25 | 27.8 | 0.952 |
| BlinkMimic 2（15 分鐘） | 0.25 | 18.0 | 0.948 |
| **MimicNow（15 分鐘，10 次）** | 0.25 | **0** | 0.954 |

## 技術架構或運作原理

1. **收集與擬合**：在 MuJoCo Warp（透過 Newton）平行跑 4,320 個環境、50 Hz 控制，把資料存入 replay buffer，訓練可微分的世界模型。
2. **更新策略**：凍結世界模型，在裡面想像 32 步，用 BPTT 直接反向傳播梯度更新策略，並加上屏障懲罰。
3. **篩檢**：約 8.5 分鐘後開始，定期在世界模型裡跑完整個動作庫，標出高風險片段；物理模擬的結果再濾掉誤報。整個訓練約 4～5 輪，最多占 16% 時間。
4. **sim-to-real**：訓練時隨機化摩擦力、關節偏移與軀幹重心，沒有隨機化馬達增益、動作延遲或外力推擠。

「失敗」的定義：骨盆高度誤差超過 0.25 m，或傾斜誤差超過 0.8。零失敗表示全程沒有越過門檻，不代表動作完美重現。

## 安裝與使用方式

最快的體驗方式是開[線上 demo](https://mimicnow.github.io/demo/)。自行訓練需要 Linux、uv、Python 3.12（含 headers）、C 編譯器與支援 CUDA 13 的 NVIDIA 驅動：

```bash
git clone https://github.com/wangyenjen/MimicNow && cd MimicNow
tools/setup_env.sh        # Isaac Lab（Newton 後端）＋鎖定版本的套件

# 資料：先在 Hugging Face 申請 bones-studio/seed，再設定 HF_TOKEN（G1 壓縮檔 23.5 GB）
.venv/bin/python tools/download_bones_seed.py
.venv/bin/python tools/prepare_bones_seed.py --workers 8 --clip-indices configs/bones_seed_paper_129514_indices.txt
.venv/bin/python tools/prepare_curricula.py

# 訓練
.venv/bin/python scripts/warm_cache.py --cache-dir runs/code_cache     # 每台機器一次，約 8 分鐘
.venv/bin/python scripts/train.py --config configs/mimicnow.yaml --seed 0 --run-dir runs/seed0 \
    --cache-dir runs/code_cache --evaluate

# 評估官方 checkpoint（RTX 5090 約 5 分鐘，同樣需要先準備資料）
.venv/bin/python scripts/evaluate.py --checkpoint checkpoints/mimicnow_seed0.pt --output runs/eval_seed0.json
```

## 適用情境

- 想在單張消費級顯卡上訓練 G1 全身動作追蹤器的研究者。
- 研究世界模型強化學習：怎麼用不完美的模型做篩檢，又避開它不可靠的區域。
- 當遙操作、動作生成等上層系統的低階控制器研究基礎。
- 想快速了解人形機器人動作追蹤現況：先玩 demo，再讀論文。

## 授權與成本

- **程式碼**：Apache-2.0；內附的 Unitree G1 模型為 BSD-3-Clause。論文為 CC BY 4.0。
- **⚠️ 訓練資料 BONES-SEED**：不含在 repo 內，須在 Hugging Face 填表申請並同意其授權。申請頁要求確認自己是**非營利機構的非商業學術使用者，或年營收低於 100 萬美元的公司**；其他情況要洽 Bones Studio。
- repo 沒有另外說明 checkpoint 是否受資料授權約束，商用前要先釐清（資料不足）。
- **成本**：免費，但需要高階 NVIDIA GPU；作者全程使用 RTX 5090（32 GB）。

## 限制與注意事項

- **15 分鐘不含前置作業**：下載與轉換資料、以及每台機器一次約 8 分鐘的編譯快取都不算在內。
- **「全部動作」是子集**：129,514 段是 SuperMimic 使用的子集，完整的 BONES-SEED 有 142,220 段。
- **零失敗包含起始姿勢調整**：305 段動作一開始雙腿太近，MimicNow 會先把腿移開。關掉調整後，10 次訓練合計出現 11 次失敗，集中在 4 段動作。
- **零失敗是模擬成績**：實機只展示若干動作，論文沒有報告實機成功率。
- **沒有實機部署程式**：repo 只有訓練、評估與資料準備。
- **追蹤精度有取捨**：屏障讓局部關節誤差增加約 2 mm；刻意讓肢體互相接觸的動作（例如拍手）需要另外放寬。
- 只支援 Unitree G1；換機器人要重新計算自碰撞幾何。不處理外部物體或不平地形。
- GPU 小時的比較跨不同型號（L40、H100、RTX 5090），不能當成同硬體的加速倍數。
- 論文是剛上傳的 v1 預印本，尚無同儕審查資訊。

### 資安檢查（2026-12-27，靜態）

- 未發現惡意程式或可疑外連。安裝腳本只抓取固定 commit 的 Isaac Lab 與鎖定版本的套件；資料下載會核對 SHA-256。
- 程式用 `torch.load(weights_only=False)` 載入權重，這種方式能執行檔案內的程式碼。repo 內附的 12 個 `.pt` 檔經掃描只含張量；**不要用它載入來路不明的 checkpoint**。

## 相關工具

- [MuJoCo](../01-機器人與具身智慧/MuJoCo.md)（底層物理引擎，訓練用其 GPU 版 MuJoCo Warp）
- [MotionBricks](../01-機器人與具身智慧/MotionBricks.md)（生成 G1 動作；MimicNow 則負責讓機器人照著動作做）
- [RP1](../01-機器人與具身智慧/RP1.md)（開源人形機器人硬體）
- SuperMimic（https://arxiv.org/abs/2610.28480 ，本方法的基礎與主要對照）
- SONIC、BlinkMimic 2、∇PO、XMimic、InstantTrack（論文中的其他動作追蹤方法）

## 資料來源

- https://arxiv.org/abs/2612.39768 （全文 PDF）
- https://mimicnow.github.io
- https://mimicnow.github.io/demo/
- https://github.com/wangyenjen/MimicNow （README、tools/README.md、原始碼）
- https://huggingface.co/datasets/bones-studio/seed （申請條件）
