# Live Imitation

- **分類**：機器人與具身智慧 / 研究
- **連結**：https://github.com/Aneeshers/live-imitation
- **專案頁**：https://aneeshers.github.io/live-imitation/

## 原清單說明

Stanford（Chelsea Finn 的 IRIS Lab）的真實機器人即時模仿學習：人用手帶著雙臂示範，diffusion policy 同時在 GPU 機器上訓練、機器人永遠跑最新權重；策略出錯就踩踏板接手修正。九個雙臂任務中七個在開機後 17–40 分鐘內達 88–100% 成功率。程式碼已公開，未標授權。

## 概述

「Live Imitation: Robot Learning in Minutes」由 Aneesh Muppidi、Lars Ankile、John Hua Yao、Ajay Sridhar、Ji Woong Kim、Chelsea Finn（Stanford University、IRIS Lab）提出。它讓真實機器人在「你教的同時」學會新的操作任務：

- 你用手直接移動手臂示範（kinesthetic teaching），也可以用 leader arm 遙操作。
- 一台 GPU 機器上的 learner 一邊即時訓練 diffusion policy，一邊回應機器人的推論請求，機器人永遠用最新權重。
- 策略出錯時踩腳踏板，手臂進入重力補償的「浮動」狀態，由人接手把任務做完。

資料規則本身是既有的 human-gated DAgger（HG-DAgger，Kelly et al., 2019），新的地方在速度：learner 在服務機器人的同時以每秒 6,800–7,700 個樣本訓練（兩張 GPU），每次策略查詢中位數 11.8 ms，人接手時部署中的權重中位數只舊 115 ms，修正在同一個 session 內就會反映在策略上。

作者特別強調用「從開機起算的實際時間」而不是「線上樣本數」來比較：樣本效率高的方法常靠離線階段、每個樣本更多運算與重訓輪次，換算成實際時間後仍要數小時甚至數天。

## 核心功能／特色

- **一個 session 從零學到獨立完成**：先手動做 10 次成功示範，learner 固定 normalization 後開始訓練；機器人視窗裡的 loss 低於 1 後改由策略開始每個 episode。
- **兩種介入方式**：策略先做、你接手完成；或你先做、交給策略、再接手完成。只有「成功 episode 裡的人類步驟」會拿來訓練，所以每次修正都要以成功收尾。
- **免手重播**：kinesthetic 示範後，機器人可以自己重播一次，讓策略看到沒有人手入鏡的動作；用遙操作時可以省略。
- **四種 learner 實作**（機器人端都相同）：
  - `learner/live_imitation.py`：自訂 CUDA kernel 版。
  - `learner/live_imitation_stock.py`：純 JAX 版，任何 JAX 支援的兩張 GPU 都能跑。
  - `learner/idql.py`：加上 critic（IDQL）的 RL 版。
  - `learner/residual.py`：在凍結策略上做殘差 RL。
- **自訂 kernel**：訓練比純 JAX 快約 2.7 倍，同時服務機器人時約快 3 倍；針對兩張 NVIDIA A40（compute capability 8.6）、3 個相機、14 個關節寫死，`docs/KERNELS.md` 說明如何移植。
- **README 報告的成績**（作者自行報告）：
  - 九個真實雙臂任務（含射箭、劃火柴）中，七個在開機後 17–40 分鐘達 88–100% 成功率；最難的兩個在一小時內達 63–69%。
  - 四個任務上與 Online HG-DAgger、EXPO-FT、HIL-SERL 比較：其中三個在任何基線開始線上學習前就達到高成功率；四個都以 2.9–6.5 倍更短的實際時間達到最佳基線的最終成功率；相同線上學習時間下高出最佳基線 12–25 個百分點。

## 技術架構或運作原理

- **機器人電腦**（有螢幕的 Linux）：接手臂、相機與腳踏板，跑控制迴圈與機器人視窗（`actor.py`），20 Hz（每步 50 ms）。
- **GPU 機器**：兩張 NVIDIA GPU，可以是機器人電腦本身、工作站或 slurm 節點；兩端透過 `wire.py` 定義的訊息溝通，用 tmux 開 learner、tunnel、robot 三個視窗。
- **安全限制**：`safety.py` 在兩端都檢查關節、速度與加速度上限。
- **作者的硬體**：兩支 Trossen WidowX AI 手臂（Ethernet，`trossen-arm` 1.10.0 驅動）、三個 USB 相機（640×480）、一個三踏板 USB 腳踏開關，以及有兩張 A40（48 GB）的 slurm 節點。
- 要換機器人，改寫 `hardware/` 裡的類別；ALOHA 類手臂的 kinesthetic 教學可參考同團隊的 FlashAloha。

## 安裝與使用方式

```bash
pip install -r requirements-robot.txt                                       # 機器人電腦
pip install -r requirements-learner.txt && bash learner/fast/build.sh 5 4   # GPU 機器，只需一次

python setup_task.py --task configs/tasks/my_task.json               # 設定重置姿勢與相機
bash scripts/launch.sh live_imitation my_task_01 my_task 12345678    # 方法、run 名稱、任務、slurm job id
tmux attach -t li_my_task_01
```

完整流程（安裝、每個指令、每個視窗、出錯怎麼辦）見 `docs/TUTORIAL.md`。拿它當比較基線前，作者要求先照 `TIPS.md` 做（免手重播、一致又多樣的示範、足夠的 episode 數、平順的動作），否則不算有效重現。需要 CUDA 12 驅動與 Python 3.8–3.11。

## 適用情境

- 手上有雙臂機器人、想在一小時內教會它一個新操作任務的研究者。
- 研究互動式模仿學習、HG-DAgger 或「以實際時間衡量」的機器人學習效率。
- 要找真實機器人上的快速線上學習基線，和 HIL-SERL 等方法比較。

## 授權與成本

- 授權：repo 未附 LICENSE 檔案，GitHub 也沒有偵測到授權（2026-12-11 查詢），預設不可自由再利用。
- 成本：需要實體雙臂機器人與兩張 NVIDIA GPU（自訂 kernel 預設 A40）；沒有雲端或付費 API 依賴。

## 限制與注意事項

- 2026-12-07 才建立的新 repo（查詢時約 95 stars、2 個 commit），成績皆為作者自行報告；論文 PDF 放在專案頁，沒有 arXiv 編號。
- 沒有預訓練權重：每個任務都在現場從零訓練。
- 自訂 kernel 寫死 3 相機、14 關節與 A40；其他配置要自己移植或改用較慢的純 JAX 版。
- 硬體層預設 Trossen WidowX AI，換平台要改 `hardware/`。
- 作者說明清理程式碼與產生程式碼時有使用 LLM 協助。

## 相關工具

- HG-DAgger、HIL-SERL、EXPO-FT（比較基線）
- IDQL（critic 版 learner 的方法）
- FlashAloha（ALOHA 類手臂的 kinesthetic 教學）
- LeRobot、SO-101 Bench（其他模仿學習生態）

## 資料來源

- https://github.com/Aneeshers/live-imitation（README、docs/TUTORIAL.md）
- https://aneeshers.github.io/live-imitation/
- https://www.threads.com/share/_7o5dEgHG（使用者提供的分享貼文，未讀取內容）
