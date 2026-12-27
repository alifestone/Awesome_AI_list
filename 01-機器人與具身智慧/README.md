# 🤖 機器人與具身智慧

讓 AI 理解物理空間、控制機器人的工具與研究：從機器人基礎模型的訓練方法、真實機器人的即時模仿學習、空間推理 agent、即時動作生成模型，到物理模擬器、操作任務基準測試（含 sim-to-real 排名驗證的 SO-101 基準），用 LLM 直接指揮機器人的工具與 robot-use agent harness，以及全開源的人形機器人硬體平台。

## 研究

### [ARC](ARC.md)

一套讓既有機器人基礎模型學會「推理」的訓練方法。它從既有的示範資料中，自動還原出以動作為依據的因果推理軌跡，再拿來微調 π0.5 等 VLA 策略模型，不需要收集新示範。

可以做到：
- 不收新資料，就替既有的 VLA／WAM 策略加強推理密集型的操作任務。
- 參考它的資料標註方法，研究推理軌跡監督與具身思維鏈。
- 目前是匿名審稿中的論文，程式碼與模型尚未釋出。

### [SpatialClaw](SpatialClaw.md)

NVIDIA 與 KAIST 的空間推理 agent（NeurIPS 2026）。主張「程式碼才是空間推理 agent 該用的動作介面」：VLM 在持久的 Jupyter kernel 裡寫 Python，呼叫 SAM3、Depth-Anything-3 等感知工具並檢查中間結果。

可以做到：
- 回答圖片、多視角、影片與 4D 場景的空間問題（距離、方位、視角轉換、動態關係）。
- 不微調模型，就替既有 VLM 加上幾何與感知工具。
- 比較「寫程式」與「結構化 tool call」兩種 agent 動作介面。

### [Live Imitation](Live-Imitation.md)

Stanford IRIS Lab（Chelsea Finn）的真實機器人即時模仿學習：人用手帶著雙臂示範，diffusion policy 同時在兩張 GPU 上訓練、機器人永遠跑最新權重（查詢中位數 11.8 ms）；策略出錯就踩踏板接手修正（HG-DAgger）。README 報告九個雙臂任務中七個在開機後 17–40 分鐘達 88–100% 成功率。⚠️ 程式碼已公開但未標授權；成績為作者自報；自訂 kernel 針對兩張 A40。

可以做到：
- 一個 session 內從零教會雙臂機器人新的操作任務（射箭、劃火柴等），不需預訓練模型。
- 加上 critic（IDQL）或殘差 RL，在模仿學習之上繼續改進。
- 當真實機器人線上學習的基線，用「開機起算的實際時間」和 HIL-SERL 等方法比較。

## 動作生成

### [MotionBricks](MotionBricks.md)

NVIDIA 的即時動作生成模型（SIGGRAPH 2026），也是 GR00T Whole-Body Control 的動作生成層。給角色最近 4 個姿勢和最多 4 個目標姿勢，模型自己補出中間的動作；同一個模型驅動人類骨架（SOMA）與 Unitree G1。專案頁報告約 15,000 FPS、約 2 ms 延遲。程式碼 Apache-2.0，模型採 NVIDIA Open Model Agreement（可商用）。

可以做到：
- 用目標姿勢組出走、跑、橫移、蹲行與多種風格的連續移動。
- 用 Smart Primitives 編出翻越、坐下、撿東西等物件互動，不用重新訓練。
- 替遊戲角色或 G1 機器人做動作補間與原型；需要 NVIDIA GPU（TensorRT）。

## 模擬

### [MuJoCo](MuJoCo.md)

Google DeepMind 維護的通用物理引擎，專門模擬會和環境接觸、互動的多關節結構，是機器人與強化學習研究的標準模擬器。Apache-2.0。

可以做到：
- 機器人控制、強化學習與 sim-to-real 前的策略訓練。
- 生物力學與肌肉骨骼模擬。
- 用 MJX／MuJoCo Warp 在 GPU 上大規模平行訓練。
- 當其他具身 AI 專案的底層模擬器（例如 quackd）。

## 基準測試

### [LIBERO](LIBERO.md)

UT Austin 的機器人操作基準（NeurIPS 2023），原本用來研究終身學習中的知識轉移：130 個語言指令任務分成 LIBERO-Spatial／Object／Goal／100 四組，附人類遙操作示範與基線演算法。建立在 robosuite（MuJoCo）上。程式碼 MIT，資料集 CC BY 4.0。

可以做到：
- 研究機器人依序學新任務時的知識轉移與遺忘問題。
- 評測 VLA 或模仿學習策略，和 OpenVLA、π0 等論文的 LIBERO 成功率直接比較。
- 用 BDDL 自訂新的操作任務，或拿現成示範資料訓練策略。

### [SO-101 Bench](SO-101-Bench.md)

以低價 SO-101 手臂為對象的語言條件空間操作基準（arXiv 2610.36420），建立在真實桌面的 Isaac Lab 數位分身上：四種任務（放進容器、旁邊、之間、方向移動）、138 個物體分三種泛化切分、主評測 916 個 episode。五個純模擬訓練的策略在實機上排名完全一致（但模擬高估成功率）；排行榜上最好的 VLA／WAM 約 61%，「LLM 寫程式 + Galaxea 0.5 抓取」的 agent 組合 83.2%。程式碼 Apache-2.0。⚠️ 單一作者；測試集不公開，上榜要把 checkpoint 交給作者評測。

可以做到：
- 在同一個模擬環境、同等訓練預算下，把自己的策略和 π0.5、GR00T、Galaxea 等基線比較。
- 用 `lerobot-eval --env.type=so101_bench` 直接評測 LeRobot 策略。
- 比較不同 LLM 當高層規劃者、搭配底層 VLA 的 agent 效果。

## LLM 控制

### [quackd](quackd.md)

用 LLM 指揮機器人的命令列工具。先註冊機器人，再從終端機、Claude（MCP）或 `.duck` 任務檔下達目標；LLM 每一步從機器人的技能清單挑一個動作執行，quackd 負責限制允許的技能、步數上限與何時需要人類確認。主要對象是 Pollen Robotics 的 Microduck（原清單誤標為 LeRobot）。

可以做到：
- 用自然語言或和 Claude 對話，指揮機器人完成目標導向的任務。
- 沒有硬體時，先在 2D 或 MuJoCo 模擬器驗證 LLM agent 迴圈。
- 替 LeRobot SO-101 手臂接上 LLM 高層規劃。
- 讓多台機器人組成「flock」分工合作。

### [uni-robot-agent](uni-robot-agent.md)

Tsinghua 與 UC Berkeley 的開源 robot-use agent harness（arXiv 2611.01560）：讓模型透過一致的觀察、工具與執行回報操作機器人，可接 Codex、Claude Code 或任何 Responses API 相容模型。論文報告同一個 Qwen3.8-Flash-Next 從 RoboProbe harness 的 RoboDojo Score 1.90 升到 31.39（純 RGB）。MIT。⚠️ 實機整合尚未釋出；分數為作者自行報告。

可以做到：
- 在 RoboDojo、RoboUse（LIBERO、RoboCasa、ManiSkill 等）、RoboLab（Isaac Lab）跑同一套 agent。
- Direct 模式直接呼叫機器人工具，或 Hybrid 模式接 Pi0.5 當底層動作模型。
- 用 Python SDK 寫自己的策略，用 dashboard 即時監看或重播 episode。

## 開源硬體平台

### [RP1](RP1.md)

RoboParty 的全開源人形機器人：身高 1.35 m、約 39 kg、24／30 自由度、跑速 ≤4 m/s。公開機構 SolidWorks 原始檔、PCB、線材、BOM、關節模組文件、Linux BSP、ROS 2 部署框架與 URDF／MJCF。⚠️ 總覽 repo 只是索引，內容分散在十多個子 repo，授權各不相同，部分沒有授權；關節模組韌體未公開，官方 Isaac Lab 訓練 repo 目前只有同公司 RPO 機器人的任務。

可以做到：
- 照著 CAD、PCB 與 BOM 自製或改裝一台人形機器人。
- 用 URDF／MJCF 在 MuJoCo 或 Isaac Lab 裡模擬 RP1；官方訓練 repo（AMP、BeyondMimic、Parkour）可當參考，但要自己改成 RP1。
- 研究行為基礎模型（UFO、P-BFM、I-BFM）與從意圖到動作的學習（INTACT-JEPA）。

## 怎麼挑

- 想**訓練或研究機器人模型**：看 ARC；手上有雙臂機器人、想**在現場邊示範邊訓練、一小時內教會新任務**：Live Imitation。
- 想讓 **VLM 理解 3D 空間**：看 SpatialClaw。
- 需要**在 GPU 上做可微分的相機幾何、位姿估計或特徵匹配**：見電腦視覺類的 [Kornia](../15-電腦視覺/Kornia.md)。
- 想**即時生成角色或人形機器人的動作**（補間、移動、物件互動）：MotionBricks。
- 想**訓練人形機器人照著參考動作做**（全身動作追蹤）：見論文類的 [MimicNow](../16-論文/MimicNow.md)。
- 想讓機械手臂**接住或攔截移動中的物體**，又沒有人類示範：見論文類的 [Think Slow, Act Fast](../16-論文/Think-Slow-Act-Fast.md)（程式碼尚未釋出）。
- 需要**模擬環境**：MuJoCo；要**評測操作策略或 VLA**：LIBERO；手上是 **SO-101／LeRobot 策略**、或想比較 **LLM agent + VLA** 的組合：SO-101 Bench；要**寫實的模擬場景**，見 3D 類的 [3DGS for model city](../02-3D-建模與生成/3D-Gaussian-Splatting-for-model-city.md)（實景重建進 Isaac Sim）、[World Labs](../02-3D-建模與生成/World-Labs.md)、[HY-World 2.0](../02-3D-建模與生成/HY-World-2.0.md)（生成可匯出的 3D 世界）與 [Kit USD Agents](../02-3D-建模與生成/Kit-USD-Agents.md)（Isaac Sim 開發）。
- 想**直接用 Claude 指揮機器人**：quackd；要**在多個模擬環境用同一套 harness 評測或研究 robot-use agent**（含開放權重模型）：uni-robot-agent。
- 想要**整台都能看到原始設計的人形機器人**（機構、電路到 ROS 2 部署）：RP1。
