# RLCode Reinforcement Learning

- **分類**：學習資源 / 課程 / 教材
- **連結**：https://github.com/rlcode/reinforcement-learning

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：repo 標語為 *Minimal and Clean Reinforcement Learning Examples*，由 RLCode 團隊維護，2017-01 建立。MIT 授權。查詢當下（2026-12-16）約 3,680 顆星、735 個 fork，最後一次 push 為 2026-06-12（新增 Montezuma's Revenge 的 Go-Explore），沒有發布 GitHub release。

## 概述

一個演算法一個檔案的強化學習範例集，從表格式方法一路寫到深度 RL。2017 年原版用 Keras＋TensorFlow 1.0 與 gym，之後整個改寫成現代版：PyTorch 2.11、gymnasium 1.2、pygame 繪圖、`pyproject.toml`＋`uv` 管理環境，並刪減成核心演算法、加入 PPO。每個檔案開頭都附論文出處與核心更新公式的說明，讀程式前先看懂數學。

## 核心功能／特色

- **Grid World（`1-grid-world/`）**：Policy Iteration、Value Iteration、SARSA、Q-Learning、Deep SARSA、REINFORCE，用 pygame 畫出格子世界與價值變化。
- **CartPole（`2-cartpole/`）**：DQN、A2C、PPO（含 GAE）；`--render` 看訓練過程、`--test` 重播訓練好的 checkpoint。
- **Atari（`3-atari/`）**：Breakout 上的 DQN 與 PPO。
- **困難探索（`4-atari-hard/`）**：Montezuma's Revenge 上的 PPO＋RND、Go-Explore 探索階段（不用神經網路，靠存檔與還原模擬器狀態）、以及 backward algorithm 的 robustification。
- **附實測數據**：README 列出在 Apple M3／M4 Max 上的訓練時間、峰值記憶體、CPU／GPU 使用率與最終分數，並附 W&B 報告連結。例如 Breakout 10M 步：DQN 約 9 小時、93.5 分；PPO 約 3.8 小時、261.9 分（單一 seed、sticky actions）。
- **W&B 記錄（選用）**：Atari 腳本加 `--wandb` 才會連網，上傳到你自己的帳號；不加就完全離線。

## 課程／教材結構

| 資料夾 | 環境 | 演算法 |
|---|---|---|
| `1-grid-world/` | 自製格子世界 | 1 Policy Iteration → 2 Value Iteration → 3 SARSA → 4 Q-Learning → 5 Deep SARSA → 6 REINFORCE |
| `2-cartpole/` | CartPole-v1 | 1 DQN → 2 A2C → 3 PPO |
| `3-atari/` | Breakout（ALE v5） | 1 DQN → 2 PPO |
| `4-atari-hard/` | Montezuma's Revenge | 1 PPO＋RND → 2 Go-Explore → 3 Robustify |

檔名編號就是建議閱讀順序；整個 repo 約 4,300 行 Python。

## 安裝與使用方式

需要 Python 3.11 與 [uv](https://docs.astral.sh/uv/)。

```bash
git clone https://github.com/rlcode/reinforcement-learning
cd reinforcement-learning
uv sync

cd 1-grid-world && uv run python 3-sarsa.py        # Grid World
cd 2-cartpole && uv run python 1-dqn.py            # CartPole 訓練
cd 2-cartpole && uv run python 1-dqn.py --render   # 邊訓練邊看
cd 2-cartpole && uv run python 1-dqn.py --test     # 重播 checkpoint
```

## 適用情境

- 讀過 Sutton & Barto 或上過 RL 課，想看每個演算法最精簡的 PyTorch 寫法。
- 想從表格式 RL 順著走到 DQN、PPO，再看困難探索問題怎麼解。
- 搭配 LLM 後訓練教材（PPO、GRPO）時，回頭補傳統 RL 的基礎。

## 授權與成本

- **MIT**，免費。
- Grid World 與 CartPole 用筆電 CPU 即可；Atari 要跑數小時（README 在 Apple M3 上 PPO 約 3.8 小時、DQN 約 9 小時），Montezuma's Revenge 的實驗用到 M4 Max 64 GB、數億幀。

## 限制與注意事項

- 只有程式碼與註解，沒有講義或影片；要先懂 RL 基本概念，英文。
- README 的演算法清單只列到 Atari，`4-atari-hard/` 只出現在 Benchmarks 表；Go-Explore 的 31,000 分是確定性搜尋結果，作者註明不能和 RL 分數直接比較，robustification 沒有從頭開始的分數。
- 所有數據都是單一 seed。
- `wiki/` 裡的 Windows／macOS 安裝指南是 2017 年舊版（Anaconda、Python 3.6），已不適用現在的 `uv` 流程。
- 依賴固定在較新的版本區間（`torch` 2.11、Python 3.11），且把 `envpool`、`ale-py`、`wandb` 都列為必裝，只想跑 Grid World 也會一起裝。
- `4-atari-hard/` 會用 `pickle` 與 `torch.load(weights_only=False)` 讀取自己產生的 demo／checkpoint；不要拿來載入別人給的檔案。

## 相關工具

- [Train LLM From Scratch](Train-LLM-From-Scratch.md)：LLM 後訓練中的 PPO／GRPO 從零實作，可和本條目的 CartPole／Atari PPO 對照。
- [Hugging Face Training Agents Course](HF-Training-Agents-Course.md)：把 RL（GRPO、多回合 RL）用在 LLM agent 上。

## 資料來源

- https://github.com/rlcode/reinforcement-learning
- https://github.com/rlcode/reinforcement-learning/blob/master/pyproject.toml
