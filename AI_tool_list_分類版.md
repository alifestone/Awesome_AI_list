# AI tool list（重新分類版）

> 依「用途」重新分組，每項附一句說明。整理日期：2026-10-14。
> 標 ⚠️ 的是需要留意的地方；標「（依名稱判斷）」的是查不到詳細資料、只能從名稱推測的項目。

---

## 🤖 機器人與具身智慧

- **研究**
    - **[ARC](https://arc-robot-reasoning.github.io/)** — 機器人基礎模型的推理訓練法：自動替既有示範資料標註「以動作為依據的因果推理」，再微調 π0.5 等 VLA，不需收新示範。程式碼與模型待釋出。
    - **[SpatialClaw](https://github.com/NVlabs/SpatialClaw)**（NVIDIA＋KAIST，NeurIPS 2026 已接受）— 以「寫程式」當動作介面的空間推理 agent：VLM 在持久 Jupyter kernel 裡呼叫 SAM3、Depth-Anything-3 等感知工具，免訓練。
    - **[Live Imitation](https://github.com/Aneeshers/live-imitation)**（Stanford IRIS Lab）— 真實機器人的即時模仿學習：人用手帶著雙臂示範，diffusion policy 同時在兩張 GPU 上訓練、機器人永遠跑最新權重；策略出錯踩踏板接手（HG-DAgger）。九個雙臂任務中七個在開機後 17–40 分鐘達 88–100% 成功率，可選加 IDQL／殘差 RL。⚠️ 未標授權；成績為作者自報；自訂 kernel 針對兩張 A40（另有純 JAX 版）；硬體層預設 Trossen WidowX AI。
- **動作生成**
    - **[MotionBricks](https://github.com/NVlabs/motionbricks)**（NVIDIA，SIGGRAPH 2026）— 即時生成人物與人形機器人動作的模組化潛在生成模型：給最近姿勢與目標姿勢自動補間，Smart Primitives 組出移動與物件互動；同一模型驅動 SOMA 人體與 Unitree G1，專案頁報告約 15,000 FPS、2 ms 延遲。程式碼 Apache-2.0，模型 NVIDIA Open Model Agreement（可商用）。⚠️ 需 NVIDIA GPU；不含訓練流程；範例動作檔僅限評估；未經實體機器人控制驗證。
- **模擬**
    - **[MuJoCo](https://github.com/google-deepmind/mujoco)** — DeepMind 的物理模擬引擎，機器人與強化學習的標準模擬器。
- **基準測試**
    - **[LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)**（UT Austin，NeurIPS 2023）— 終身機器人學習的操作基準：130 個語言指令任務、四個任務組（Spatial／Object／Goal／100），附人類示範；也是評測 VLA 最常用的模擬基準之一。建立在 robosuite（MuJoCo）上。程式碼 MIT，資料集 CC BY 4.0。
    - **[SO-101 Bench](https://github.com/5hadytru/so101_bench)**（arXiv 2610.36420）— 低價 SO-101 手臂的語言條件空間操作基準：Isaac Lab 數位分身、四種任務、138 個物體三種泛化切分、主評測 916 episode；五個純模擬訓練策略在實機排名一致（模擬高估成功率）。最佳 VLA／WAM 約 61%，LLM agent（GPT-6.1 Sol + PyRUA-Lean）+ Galaxea 0.5 達 83.2%。支援 LeRobot 評測。程式碼 Apache-2.0。⚠️ 單一作者；測試集不公開，上榜需交 checkpoint 給作者；需 Isaac Sim 5.1 + RTX GPU。
- **LLM 控制**
    - **[quackd](https://github.com/rokbenko/quackd)** — 用自然語言 + LLM 指揮 Pollen Robotics 的 Microduck 雙足小機器人，內建模擬器與 MCP。⚠️ 原清單標為 LeRobot，實際針對的是 Microduck。
    - **[uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)**（Tsinghua × UC Berkeley，arXiv 2611.01560）— 統一的 robot-use agent harness：一致的觀察、工具與執行回報，支援 Codex／Claude Code runtime、Direct 或 Hybrid（Pi0.5）模式，涵蓋 RoboDojo、RoboUse、RoboLab。論文報告同一個 Qwen3.8-Flash-Next 從 RoboProbe 的 RoboDojo Score 1.90 升到 31.39。MIT。⚠️ 實機整合尚未釋出；分數為作者自行報告。
- **開源硬體平台**
    - **[RP1](https://github.com/Roboparty/RP1)**（RoboParty）— 全開源人形機器人平台（1.35 m、24／30 自由度）：機構 CAD、PCB、BOM、關節模組文件、Linux BSP、ROS 2 部署與 URDF／MJCF 都公開，分散在十多個子 repo。⚠️ 各子 repo 授權不同（CERN-OHL-W、CC-BY、GPL-3.0），部分未標授權；關節韌體未公開，官方訓練 repo 只有 RPO 機器人的任務；整機未公開售價。

---

## 🧊 3D 建模與生成

> 開放權重的 3D 生成模型依用途收在這裡，不放「🧩 模型」。

- **CAD / 參數化建模**
    - **[FreeCAD MCP](https://github.com/neka-nat/freecad-mcp)** — 讓 AI 透過 MCP 操作 FreeCAD。
    - **[Rhino MCP](https://github.com/jingcheng-chen/rhinomcp)** — 讓 AI 透過 MCP 操作 Rhino。
    - **[MAC – Multi-Agent CAD](https://github.com/Pan-Chera/Multi-Agent-CAD)** — 四個 agent 分工的 text-to-CAD（build123d），直接輸出可列印的 STEP/STL，token 用量約為單一 agent 的 1/116。
    - **[text-to-cad](https://github.com/earthtojake/text-to-cad)** — 給 Claude Code、Codex、Cursor、Gemini 等 agent 的 CAD 外掛／skill 組：本機用 build123d 產生 STEP／STL／3MF／GLB，附 DFM／DfAM 檢查、工程圖、DXF、URDF／SDF、step.parts 現成零件、切片與 Bambu Lab 送印。MIT；預設送出匿名遙測。
    - **[USD BRep](https://github.com/NVIDIA-Omniverse/usd-brep)** — NVIDIA Omniverse 開源的 NURBS BRep 實體建模函式庫（C++／Python），可原生匯入匯出 OpenUSD；附 text-to-3D 資產生成的 agent skill。
- **Blender × Agent**
    - **[cc-blender-skill](https://github.com/RobLe3/cc-blender-skill)** — Claude Code skill 外掛，經 Blender MCP 用自然語言建模、上材質、打光、運鏡、渲染、做動畫與匯出。
    - **[MCP for Blender](https://github.com/ahujasid/mcp-for-blender)** — 社群版 Blender MCP（原 blender-mcp），讓任何 LLM 在執行中的 Blender 裡用提示詞建模與搭場景。
    - **[TheLongSilence](https://github.com/achimala/TheLongSilence)** — Claude Opus 5 做的瀏覽器太空探索遊戲；repo 裡附有 `.claude/skills/blender-hardsurface` 硬表面建模 skill（原清單收錄的應是這個）。
    - **[AnyMachine](https://github.com/apekshik/anymachine)** — 讓 agent（作者用 Claude Code）以 Blender Python 腳本做出真的會動的機械與道具：鉸鏈、腿、軟質物件，每個關節一個 0–1 參數並烘成 glTF action，自動檢查穿模與腳滑；代表作是一支腳本生成的 30 公尺液壓步行機 Stilt。MIT。⚠️ 實驗性質，沒有 API。
    - **[Scenario for Blender](https://github.com/scenario-labs/blender-plugin)**（[手冊](https://blender.scenario.com/)）— Scenario 官方 Blender 5.0+ 擴充：在視窗內用 Scenario 雲端生成圖片、影片、3D、PBR 材質、音訊、360 環境／HDRI，另有 Blockout（文字 → 灰模）與 Render Image／Video；內建本機 MCP server 給 Claude Code 等 agent。GPL-3.0-or-later，⚠️ 實驗性質，需帳號且生成消耗點數。
- **OpenUSD / Omniverse × Agent**
    - **[Kit USD Agents](https://github.com/NVIDIA-Omniverse/kit-usd-agents)** — NVIDIA 官方 Chat USD（白話編輯 Omniverse USD 場景）＋ USD／Kit／OmniUI／Isaac Sim 開發用 MCP 伺服器。
- **AI 生成 3D 資產**
    - **[Hyper3D（Rodin）](https://hyper3d.ai/)** — AI 生成 3D 模型。（已移除原連結的廣告追蹤參數）
    - **[TRELLIS.2](https://github.com/microsoft/TRELLIS.2)** — Microsoft 開源 4B 參數圖片生成 3D 模型，產出含完整 PBR 材質的 GLB（MIT；⚠️ 相依的 nvdiffrast／nvdiffrec 限非商業）。
    - **[Hunyuan3D 2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1)** — 騰訊開源圖片生成 3D 系統，形狀＋PBR 貼圖兩階段（⚠️ 社群授權，排除歐盟／英國／南韓）。
    - **[Stable Fast 3D](https://github.com/Stability-AI/stable-fast-3d)** — Stability AI 單圖約 0.5 秒重建已展 UV 的貼圖網格（⚠️ 社群授權，年營收超過 100 萬美元須企業授權）。
    - **[Idol](https://github.com/speridlabs/idol-sdk)**（Speridlabs）— 單張圖片生成最多 1,048,576 個 3D 高斯並補出背面，輸出標準 3DGS `.ply`，峰值約 7.2 GB 顯存；建立在 TripoSplat 上，官方基準勝過 TripoSplat、TRELLIS、LGM（自評）。Apache-2.0。⚠️ 需申請 DINOv3 與 FLUX.2-dev（取 VAE）存取權，後者標示非商業授權；輸出是點雲不是網格。
    - **[Meshy MCP Server](https://github.com/meshy-dev/meshy-mcp-server)** — Meshy 官方 MCP，讓 agent 生成 3D、重新網格化、重新貼圖、綁骨、做動畫與 3D 列印處理（需付費 API）。
    - **[MeshAnything](https://github.com/buaacyw/MeshAnything)**（ICLR 2025；[V2](https://github.com/buaacyw/MeshAnythingV2) 為 ICCV 2025）— 把掃描、重建或生成的稠密網格／點雲轉成像美術手做的低面數網格（V1 最多 800 面、V2 1,600 面），相當於 AI 自動重新拓撲。⚠️ S-Lab 授權，僅限非商業。
    - **[AssetFurnace](https://github.com/Bingeljell/image-to-3dlab)**（[官網](https://assetfurnace.com)）— 本機開源 3D 資產工作室：文字／圖片 → 參考圖 → 3D（可選 Pixal3D、TRELLIS.2、Hunyuan3D、Stable Fast 3D）→ 減面清理、Pixel Match → 自動綁骨並套 21 種動作，輸出遊戲用 GLB；支援 Apple Silicon、NVIDIA、AMD，附 MCP server。App 為 Apache-2.0，⚠️ 各後端模型授權不同；另有付費雲端版。
    - **[img2threejs](https://github.com/img2threejs/img2threejs)**（[展示廊](https://img2threejs.io/)）— 給 Claude Code、Codex 等 agent 的 skill：一張參考圖 → 用 TypeScript 寫出程序化的 Three.js 模型（不抽網格、不用現成素材），附 pivot／socket 可直接做動畫；分階段渲染比對、品質閘門、省 token，另有角色綁骨、CS2 武器、轉 GLB 等外掛。Apache-2.0。
    - **[Charakuru（きゃらくる）](https://github.com/nanocle/Charakuru)**（[Tripo 介紹頁](https://www.tripo3d.ai/3d-tools/3d-avatar-maker-by-nano-charakuru)）— 一張角色全身圖 → 綁骨、擺動物、表情齊全的 VRM 1.0 虛擬形象：本機 App ＋ Claude Code／Codex 用的 Skills，七步逐步審核，agent 用 Tripo 生成網格並操作 Blender。需 Tripo 點數；⚠️ 自訂 source-available 授權（非開源；成品可販售，年營收／募資達 1 億日圓的公司需另簽）。
- **世界模型**
    - **[World Labs](https://www.worldlabs.ai/)** — 生成可探索 3D 世界的服務（Marble）。
    - **[HY-World 2.0](https://github.com/Tencent-Hunyuan/HY-World-2.0)** — 騰訊混元 3D 世界模型，文字／圖片生成可走動的 3D 世界，也能從照片影片重建（⚠️ 排除歐盟／英國／南韓）。
    - **[Matrix-Game](https://github.com/SkyworkAI/Matrix-Game)**（Skywork AI）— 開源互動世界模型系列：3.0 依鍵盤滑鼠動作即時生成可探索的第一人稱影片（5B，官方稱 720p 40 FPS，含長時記憶）；4.0 改由遊戲引擎跑玩法、模型把低多邊形畫面神經渲染成精緻畫面，RTX 5070 Ti 起可跑。Apache-2.0（1.0／2.0 為 MIT）。⚠️ 3.0 需 A／H 系列 GPU；HF 模型卡的 clone 與下載指令有誤。
    - **[StreamRender-H3](https://nvlabs.github.io/Sana/Sol-Engine/StreamRender-H3/)**（NVIDIA Research）— 「程式碼跑世界、影片模型畫畫面」：three.js 賽車遊戲每幀輸出語意圖，以 MiniMax-H3 蒸餾成 2 步的串流模型即時畫成寫實影片，換參考圖就換天氣與風格。程式碼與權重公開。⚠️ 需同一 NVLink 域內 8 張資料中心級 GPU（官方用 GB200）；權重為 MiniMax-H3 社群授權，排除歐盟／英國／南韓／美國；目前只有賽車場景。
- **3D 重建與高斯點雲**
    - **[3D Gaussian Splatting for model city](https://github.com/rakeshsuthar6322/3d_gaussian_splatting_for_model_city)** — 手機繞拍影片 → COLMAP + Nerfstudio 訓練 3DGS → 輸出 PLY／USDZ，再生成碰撞網格放進 Isaac Sim 的實景數位分身管線。⚠️ 未附授權檔。
    - **[SuperSplat](https://github.com/playcanvas/supersplat)** — 瀏覽器內檢視、編輯、最佳化並發布 3D 高斯點雲的開源編輯器。
    - **[3D Model Anything](https://github.com/wesbos/3d-model-anything)**（Wes Bos）— iPhone LiDAR app 掃房間（RoomPlan、網格、帶位姿照片、深度），再用附的 scan-to-threejs skill 讓 agent 重建成可編輯的 Three.js 場景，並以同機位渲染對照原照片反覆修正；附檢視器與辦公室示範。程式碼與 skill 為 MIT。⚠️ 需 LiDAR iPhone、自行 Xcode 建置；只針對室內。
    - **[SHARP](https://github.com/apple/ml-sharp)**（Apple，ICLR 2026）— 單張照片一次前饋、一般 GPU 不到一秒推論出整個場景的公制尺度 3D 高斯點雲（`.ply`），可在原機位附近即時渲染新視角；官方稱 LPIPS 比先前最佳降 25–34%（自評）。預測可跑 CPU／CUDA／MPS，渲染影片限 CUDA。程式碼寬鬆授權。⚠️ 權重僅限非商業研究。
    - **[Difix3D+](https://github.com/nv-tlabs/Difix3D)**（NVIDIA，CVPR 2025 Oral）— 用單步擴散模型修復 NeRF／3DGS 新視角的漂浮物、破洞與模糊，可在重建途中蒸餾回 3D，或在渲染後逐張修；附 nerfstudio、gsplat 範例。⚠️ 限非商業；官方已視為上一代，建議改用可商用的後繼版 [Fixer](https://github.com/nv-tlabs/Fixer)。

---

## 🎬 影片製作

- **Agent 影片製作系統（從主題到成片）**
    - **[OpenMontage](https://github.com/calesthio/OpenMontage)** — 開源 agentic 影片製作系統，把 Claude Code / Cursor 變成影片工作室；多條 pipeline（解說動畫、預告片、紀錄片、Podcast 剪片、多語配音…），可接本地 ComfyUI。AGPL-3.0。
    - **[MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo/blob/main/README-en.md)** — 輸入主題，自動產生文案、素材、字幕、配音與背景音樂的短影音生成器。
    - **[video-autopilot-kit](https://github.com/Hao0321/video-autopilot-kit)** — **（已退休，改用 [Editkin](https://github.com/Hao0321/Editkin/releases/latest)）** YouTube／短影音自動化框架（繁中文件）：長片、Shorts、訪談三條產線，ffmpeg QA。v0.29.0 已移除所有程式。
    - **[AI video drama platform](https://github.com/dc-tw/ai-video-drama-platform)** — 非常早期的 AI 短劇實驗專案：故事大綱 → LLM 結構化分鏡 → ComfyUI 產圖 → FFmpeg 合成，目前只是後端骨架。⚠️ 未附授權檔。
    - **[OpenDirector](https://github.com/seme-org/open-director)** — 自架的 AI 影片工作室：一句話 → 9 個 agent 產出故事、分鏡、角色、配音與配樂並渲染；另有批次量產短影音模式。Docker 部署。LGPL-3.0。
    - **[AutoMV](https://github.com/multimodal-art-projection/AutoMV)**（M-A-P，arXiv 2512.12196）— 輸入整首歌生成長篇 MV 的多 agent 系統：音樂分析 → 編劇／導演 agent → 關鍵幀與影片生成（含對嘴）→ 驗證。依賴豆包、即夢、Gemini 等 API。Apache-2.0。
    - **[ViMax](https://github.com/HKUDS/ViMax)**（港大 HKUDS，arXiv 2606.07649）— 點子／劇本／小說 → 編劇、導演、製片 agent → 逐鏡生成長片；可把自己的照片放進故事（AutoCameo），有 TUI 與 Web UI。MIT。
    - **[PenShot](https://pypi.org/project/penshot/)**（[原始碼](https://github.com/neopen/story-shot-agent)）— 劇本分鏡 agent：把任何劇本拆成鏡頭片段，輸出給 Sora／Veo／可靈用的中英提示詞與音訊提示詞，角色跨片段一致；有 SDK、REST、MCP。不直接出影片。MIT。
    - **[Jellyfish](https://github.com/Forget-C/Jellyfish)** — 自架的 AI 短劇製作工作台：劇本拆分鏡、抽角色／場景／道具／服裝維持一致，鏡頭就緒後派發圖片／影片生成，統一任務中心追蹤。React＋FastAPI，Docker Compose 部署。Apache-2.0。⚠️ 內建供應商只有 OpenAI、火山引擎、阿里百鍊；介面以簡中為主。
- **程式化影片（程式碼 → 影片）**
    - **[Remotion](https://github.com/remotion-dev/remotion)** — 用 React 元件寫影片的老牌框架，有官方 agent skills；也是 Cinetic、OpenMontage 的渲染引擎。⚠️ 自訂授權：個人與 3 人以下公司免費，較大的公司需付費。
    - **[HyperFrames](https://github.com/heygen-com/hyperframes)**（HeyGen）— 寫 HTML/CSS/動畫，渲染成確定性 MP4，專為 AI agent 設計。Apache-2.0。
    - **[Manim](https://github.com/3b1b/manim)**（3Blue1Brown）— 用 Python 寫精準數學動畫的引擎（ManimGL，`pip install manimgl`），3Blue1Brown 影片的製作工具；另有社群版 [Manim CE](https://github.com/ManimCommunity/manim)，兩版不相容。本身不是 AI 工具。MIT。
    - **[MoviePy](https://github.com/Zulko/moviepy)** — 用 Python 寫程式剪片的老牌函式庫：剪裁、串接、疊字幕標題、合成與自訂特效，輸出 MP4／WebM／GIF；底層呼叫 FFmpeg。本身不是 AI 工具。⚠️ v2.0 與 v1 不相容，舊教學語法常失效。MIT。
    - **[Cinetic](https://github.com/Leonxlnx/cinetic)** — 讓 coding agent「導演」短片的 skill：先構思故事，再定品牌、配樂、渲染，最後由多個評審角色檢查。MIT。
    - **[onetake](https://github.com/feitangyuan/onetake)** — Claude Agent Skill，做「一鏡到底」的產品發表片、預告與功能演示動效。⚠️ PolyForm Noncommercial（非商用）。
    - **[Moodreel](https://github.com/gnipbao/moodreel)**（gnipbao）— 「Moodboard in, reel out」：本機量測參考影片的配色、質感、時間、緩動與運鏡，讓 coding agent 寫成每個數值都有出處的風格包，再用程式碼畫出同風格的新片（不用影像生成）；`compare`／`diff` 逐鏡比對、算剪接點偏差幾幀。附配樂與對拍、交付檢查，可匯出到 HyperFrames／Remotion。核心 MIT。⚠️ pre-alpha；量測準度只在程式渲染測試片上驗證；選用的 `kit/3dcv` 為 CC BY-NC-SA（非商用）。
- **剪輯 / 處理**
    - **[ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** — 給 coding agent 的本地 FFmpeg 剪輯 skill：剪接、字幕、響度、調色、平台交付檢查等 42 個工具，也可當 MCP。
    - **[ChatCut](https://github.com/ChatCut-Inc/agent-plugin)** — 線上對話式剪輯服務；agent-plugin 讓 coding agent 透過 MCP 直接改 ChatCut 雲端專案的時間軸。商業服務。
    - **[SpokesX](https://www.spokesx.com)**（[免費工具集](https://www.spokesx.com/tools)）— 多品牌空間 AI 發言人行銷影片工作台（數位人演講＋實拍素材＋提示詞 B-Roll 分鏡與多語匯出；商業付費 SaaS，年付 US$35/月起），另附 18 款免登入、零上傳純瀏覽器影音工具（YouTube `00:00` 章節與 Open Graph `og:video` 卡片生成、`VideoObject` Schema、`LUFS` 響度、HTML5 `<video>` LCP 碼率與 SRT/VTT 字幕可讀性檢測）。⚠️ 營運者未揭露公司名稱；素材會交給第三方 AI 業者，發佈功能需授權社群帳號；無免費試用，退費受限。
    - **[Palmier Pro](https://github.com/palmier-io/palmier-pro)** — 為 AI 打造的 macOS 剪輯軟體，內建 AI 生成並開放 MCP，agent 和人可以編輯同一條時間軸。⚠️ v0.7.6 之後改為專有授權。
    - **[FilmCraft](https://github.com/storytold/filmcraft)** — 純 Rust 開源非線性剪輯軟體（alpha），每個操作都是 agent 可呼叫的命令，UI、CLI 與 MCP 共用；內建調色、特效、混音與字幕。MIT 或 Apache-2.0。⚠️ 尚不能開啟 .prproj。
- **AI 影片生成**
    - **[WanGP](https://github.com/deepbeepmeep/WanGP)** — 給低階顯卡的本機生成 App：一個網頁介面跑 Wan、LTX、Hunyuan Video、MiniMax H3 等影片模型，另含圖像、TTS 與 3D 模型，部分只要 6 GB VRAM；有 MCP server 與內建 agent Deepy。⚠️ WanGP Community License：免費、作品可商用，但不得轉售或提供付費服務。
    - **[FreeVideo](https://github.com/FlashML-org/FreeVideo)** — 在 8 GB VRAM＋16 GB RAM 的電腦本機跑 MiniMax H3 影片模型（OpenVDN 的 8 步 VDN-H3）：依硬體自動分配權重與精度，ComfyUI 外掛＋Windows／Mac／Linux 一鍵啟動器；文生影片、首尾幀、時間軸剪輯與長影片，可讓 Claude Code 等 agent 操作。Apache-2.0。⚠️ 模型授權排除歐盟／英國／南韓／美國；Mac 版實驗性，10 秒影片約 22～42 分鐘。
    - **[Higgsfield MCP](https://higgsfield.ai/mcp)** — 讓 Claude 不需 API key 呼叫 30 多個圖像／影片模型，再串 Blender、After Effects，交付可繼續編輯的 AE 專案。商業服務。
    - **[MartLLM](https://martllm.com/?ref=agent:awesome-ai-list)** — AI 模型市集的 MCP server 與 Claude 外掛：一個帳號、一份預付餘額，讓 Claude、ChatGPT、Cursor 先報價再生成影片、圖片、音樂與語音；免帳號的 `/mcp/public` 只能查價。商業服務（外掛 MIT）。
    - **[BeatDesign](https://github.com/BeatAPI/BeatDesign)**（BeatAPI）— 本機版的 Higgsfield：無限畫布生成圖片／影片，接到瀏覽器內的時間軸剪輯並匯出 MP4；29 個 MCP tool 讓 Claude Code 等 agent 操作同一個專案。生成只接 BeatAPI（需自備 key）。Apache-2.0。
    - **[LibTV Skills](https://github.com/libtv-labs/libtv-skills)**（LiblibAI）— LibTV 平台的官方 agent skill：把一句話原樣交給 LibTV 後端 agent 選模型（Seedance、Kling、Wan、NanoBanana、Midjourney…）並編排生圖／生影片、短劇、MV，skill 只負責上傳、輪詢、下載。`npx skills add` 安裝。MIT（生成需會員積分）。⚠️ 不能指定模型與參數、後端改寫 prompt；不預估積分，有使用者回報積分快速耗盡；repo 自 2026-03 後未更新。
    - **[Code Video Model](https://code-video-model.github.io/)** — 研究專案：文字 → 可編輯 Three.js 場景 → 代理影片 + 參考圖 → 影片模型生成，鏡位、動作、物理都能靠改程式控制。Apache-2.0。⚠️ 需 GPU 與多個外部模型／API。
    - **[Index-AniSora](https://github.com/bilibili/Index-anisora)**（bilibili，IJCAI'25）— 開源動漫影片生成模型：圖生影片、角色 360 度旋轉、任意幀推論、風格轉換、多模態引導。Apache 2.0。⚠️ 原清單連到 [cnb.cool 的第三方鏡像](https://cnb.cool/dfdfsd/anisora)，缺 V3，建議改用官方 repo。
- **影片理解**
    - **[claude-video（/watch）](https://github.com/bradautomates/claude-video)** — 讓 Claude「看」影片：下載、抽幀、轉錄後交給模型分析。
    - **[hook-lab](https://github.com/hongfamonvAI/hook-lab)** — Claude Code skill：拆解 TikTok／Reels／Shorts 的開場鉤子、腳本結構與爆紅原因，並給小紅書、視頻號的改寫方向。MIT。
- **虛擬主播 / 2D 虛擬形象**
    - **[Keshin2D](https://github.com/rotejin/Keshin2D)**（rotejin）— 瀏覽器（WebGL2）裡的 2D 角色 avatar：轉頭、視線、眨眼、22 種表情、麥克風母音對嘴、頭髮飾品擺動；滑鼠／網路攝影機（內附 MediaPipe，離線可用）／自動演出驅動，可透明輸出到 OBS。只需 Python 標準函式庫＋瀏覽器。附 partsgen：讓 coding agent 用 Codex CLI 生圖，從一張角色圖做出模型。[線上試玩](https://rotejin.github.io/Keshin2D/)。MIT。⚠️ 做模型只在 Windows 驗證、需 OpenAI 訂閱與 Vulkan GPU，品質尚不穩定；OBS 上未驗證。
    - **[Live2D Forge](https://github.com/pengx17/live2d-forge)**（pengx17）— 一張角色插圖 → 分層 2K PSD → 單檔 `.k2d` avatar，自動拆圖層、綁定與品管，瀏覽器 WebGPU 播放（頭部轉向、髮束／布料物理、重打光、對嘴、臉部追蹤）。拆圖用 Gemini NanoBanana 3 API（免 GPU）或 See-through（Colab／24 GB GPU）。[線上展示](https://live2d-forge.pages.dev/stage/)。MIT。⚠️ 非 Live2D 官方、不輸出 Cubism 格式；v0.1.0 新專案；圖會送到 Gemini／OpenAI，未設 key 時借用本機已登入的 codex／claude CLI。
- **角色參考素材**
    - **[AIモデル顔データベース](https://ai-portrait-gallery.pages.dev/)**（あぎ）— 免費 AI 人像參考圖庫，讓生圖／影片的角色臉孔一致：1,499 張 AI 生成的虛構人物（正面大頭照 893、半身生活照 606），依髮型篩選、下載原尺寸 PNG，metadata 已移除。日文網站。CC0 1.0。⚠️ 只有年輕東亞女性；不公開模型與 prompt；網站請求勿直接轉載圖檔。
- **作品與案例**
    - **[PDoomVideo](https://github.com/JohnHeibel/PDoomVideo)** — Claude Opus 5.5 在 Claude Code 裡生成的音樂 MV 原始碼，可當程式化動畫參考。
    - **[Awesome Opus 5.5 Videos](https://github.com/yihui-dev/awesome-opus5-5-videos)** — 社群用 Claude Opus 5.5 寫程式（Canvas、SVG、Three.js、GSAP、shader）做出的動畫影片清單：703 個 prompt，分動態設計、解說、3D、遊戲四類，每個連回原貼文，418 個可在 Skillry 看重製版對照。MIT。⚠️ 約 3 成 prompt 不完整；只有 prompt、沒有原始碼。
    - **[agent-demos](https://github.com/RezAIT00/agent-demos)** — 同一份 prompt 原文交給不同模型與 coding agent（Claude Code、Codex、Antigravity、Devin、無工具 API）的產出對照：23 個全程式碼題目（three.js 場景、程式配樂動畫短片、遊戲、Blender／UE5），每個產出附原始碼、成片、agent 筆記與 `generation.json`。⚠️ 未附授權檔；多數題目只有一個產出。

---

## 🎨 設計 / 前端

- **網站設計提示詞**
    - **[MotionSites](https://motionsites.ai/)** — 給 Lovable、Bolt、Cursor、Claude 用的高質感（3D／動態）網站 prompt 庫，另有 MCP。
- **網頁平台最佳實務**
    - **[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)**（Google Chrome）— 讓 coding agent 寫 HTML／CSS／前端 JS 時改用現代原生功能的 skill：本機搜尋 203 份指南（250 個功能），依 Baseline 決定退回方案，附 `legacy-scan` 與 `chrome-extensions` 套件。Apache-2.0（指南 CC-BY 4.0）。⚠️ 預設開啟遙測。
- **網頁動畫與插圖**
    - **[GSAP Skills](https://github.com/greensock/gsap-skills)**（GreenSock）— 官方給 coding agent 的 GSAP 動畫 skill 組：時間軸、ScrollTrigger、外掛與框架整合。MIT。
    - **[Hairline](https://github.com/lucasmarkes/hairline)** — 會回應滑鼠的細線等角互動插圖（React 元件），附 `hairline-create` skill 讓 agent 畫出風格一致的新圖形。MIT。
    - **[Motion Prompt](https://github.com/showheyohtaki/motion-prompt)** — 168 個具名動態效果（動態圖形、鏡頭運動、UI 元件、landing page 特效、攝影風格），讓你用名稱向 AI 描述想要的動作，附 `motion-prompt` skill。MIT。⚠️ 名稱清單目前僅英文與日文。
- **網頁 3D**
    - **[three.js](https://github.com/mrdoob/three.js)** — 網頁上最常用的 JavaScript 3D 函式庫，支援 WebGL／WebGPU，MIT。
    - **[threejs-skills](https://github.com/CloudAI-X/threejs-skills)** — 教 Claude Code 正確使用 three.js 的 10 個 skill，從 shader 到後製特效。⚠️ 未附 LICENSE 檔。
- **簡報**
    - **[open-slide](https://github.com/open-slide/open-slide)** — 為 AI agent 打造的簡報框架：用自然語言描述，由 Claude Code 等 agent 寫 React 投影片，可匯出 HTML／PDF／PPTX。MIT。
- **作品與案例**
    - **[Anatomy](https://github.com/thebuggeddev/anatomy)** — 用 Three.js 做的互動式 3D 人體解剖瀏覽器（由 GPT 生成），偏參考作品而非工具。（原放在 3D 建模與生成）

---

## 🎵 音訊

- **[Basic Pitch](https://github.com/spotify/basic-pitch)**（Spotify）— 音訊轉 MIDI 的輕量模型。
- **[earshot](https://github.com/Leonxlnx/earshot)** — 給 coding agent 的「耳朵」：描述、比對、搜尋、檢查聲音與影片的聲畫同步，也能用程式碼做音效；本機 CPU 執行，有 CLI 與 MCP server。Cinetic 同作者。MIT。
- **[VoiceStudio](https://github.com/debpalash/VoiceStudio)**（原名 OmniVoice Studio）— 全本機的 ElevenLabs 替代品：聲音複製、聲音設計、影片翻譯配音、聽寫、轉錄、有聲書；預設 OmniVoice 引擎（646 種語言），可換數十種開源 TTS／ASR 引擎；桌面、Docker、手機版，有本機 API 與 MCP server。AGPL-3.0，模型各有授權。
- **[ACE-Step 1.5](https://github.com/ace-step/ACE-Step-1.5)**（ACE Studio × StepFun）— 本機音樂生成模型：文字／歌詞生成含人聲的整首歌（10 秒～10 分鐘），RTX 3090 不到 10 秒、最低 4 GB VRAM；支援翻唱、局部重繪、音軌分離、Vocal2BGM、LoRA 微調；Gradio、REST API、VST3 外掛。MIT。
- **[dettato](https://github.com/kobimusic/dettato)**（KobiMusic）— 多樂器音訊轉 MIDI：整首混音輸出每種樂器一軌加鼓軌；四個小模型串成（共 28.1M 參數），作者自評勝過 1.3B 的 MuScriptor；不用版權錄音訓練；分軌仍是弱點，輸出為未量化的演奏 MIDI。Apache-2.0。

---

## 🧠 Agent 框架與編排

- **框架**
    - **[DSPy](https://github.com/stanfordnlp/dspy)** — 用「寫程式」而非手調 prompt 來建構與最佳化 LLM 管線：Signature 描述任務、Module 組合程式、GEPA／MIPROv2 等最佳化器依指標自動調 prompt 或權重。MIT。3.5 版（2026-11）起不再強制相依 LiteLLM、預設改用 XMLAdapter，RLM、Flex、GEPA 轉正。
    - **[CrewAI](https://github.com/crewAIInc/crewAI)** — 多 agent 角色協作框架。（原放在 Video，已移到這裡）
    - **[Pipecat](https://github.com/pipecat-ai/pipecat)** — 即時語音／多模態對話 agent 框架。（原放在 Video，已移到這裡）
    - **[Swamp](https://github.com/swamp-club/swamp)**（Elder Swamp Club）— 讓 coding agent 把自動化拆成可重用 behavior（TypeScript 型別 + YAML 定義）並接成 workflow（CEL 串資料的 DAG）的 CLI，含 extension registry、vault、版本化 datastore 與執行紀錄；`swamp repo init` 支援 Claude Code、Cursor、Codex 等九種 agent。範例偏雲端維運。原始碼 AGPLv3，官方執行檔商業授權。⚠️ 每個指令都需 swamp-club.com 帳號；預設開啟使用遙測（可關）。
- **Coding agent**
    - **[Cline](https://github.com/cline/cline)** — VS Code 裡的自主 coding agent。
    - **[dsh-superagent](https://github.com/deepseek-ai/dsh-superagent-prototype)** — DeepSeek 的主動式 coding agent 研究原型（DeepSeek Harness bundle）：常駐一個 GitHub repo，可選接飛書；允許清單上的人 @ 它就開工單，在獨立 session 與目錄裡實作並回原對話回覆或開 PR，後續討論自動送到負責的 executor。主動工作需符合團隊規則，預設只記錄（`observe`）；附監督面板。MIT。⚠️ 非正式產品；worker 以 `danger-full-access`、操作者帳號執行，建議用專用 OS 帳號。
- **Coding agent 外掛與 skill 組**
    - **[Claude Octopus](https://github.com/nyldn/claude-octopus)** — Claude Code 外掛，讓 Codex、Gemini 等多個模型交叉審查、辯論，有共識閘門。
    - **[pstack](https://github.com/michael-denyer/pstack-claude)** — Cursor pstack skill 組的移植版，支援 Claude Code、Codex、Copilot、Pi：`poteto-mode` 依任務挑流程，搭配多模型審查（arena、interrogate）、PR 照顧與自我改進 skill。MIT。
    - **[agency-agents](https://github.com/msitarzewski/agency-agents)** — 各種專業角色的 agent 人設集合。
    - **[yao-meta-skill](https://github.com/yaojingang/yao-meta-skill)** — 建立、評測、打包與治理 agent skill 的 meta-skill（「Skill OS」），附 skill 供應鏈安全政策（[security/](https://github.com/yaojingang/yao-meta-skill/tree/main/security)）：網路、檔案寫入、子程序權限核准與發布前信任報告。MIT。（原放在資安）
    - **[TokenEconomizer](https://github.com/microsoft/TokenEconomizer)**（Microsoft Research）— coding agent 成本控制外掛（Claude Code、Codex、Copilot CLI、Pi）：從同一 repo 過去的 session 學習，記住 repo 事實、排除沒用到的工具、偵測失敗迴圈並提示換方法，不改 agent 本身。論文自述 SWE-Bench 上平均成本降 18.4–30.9%。Apache-2.0。⚠️ v0.1.0，支援版本範圍窄。
    - **[desloppify](https://github.com/peteromallet/desloppify)** — 讓 coding agent 整理 vibe coding 程式碼的 harness：機械式偵測（死碼、重複、複雜度）+ LLM 主觀審查（命名、抽象、模組邊界）算出健康分數，照優先佇列反覆修，狀態跨 session 保存，設計成難以刷分。支援 Claude Code、Codex、Cursor 等與 29 種語言。⚠️ 授權為作者自訂的 OSNL（非 OSI 開源）：內部使用免費，非開源公司包進產品散布需依營收付費。
    - **[Matt Pocock Skills](https://github.com/mattpocock/skills)** — Matt Pocock 的個人 agent skill 組（「Skills for Real Engineers」），約 27 個短小、可組合的純 Markdown skill，支援 Claude Code、Codex、Copilot、Gemini CLI 等：`/grill-me`／`/grill-with-docs` 先追問對齊並建立術語表與 ADR，`to-spec` → `to-tickets` → `implement`（TDD + 兩軸 code review），另有 `diagnosing-bugs`、`improve-codebase-architecture` 等。MIT。
    - **[Superpowers](https://github.com/obra/superpowers)**（Jesse Vincent／Prime Radiant）— 自動觸發的 coding agent 開發方法論：15 個 skill 經 SessionStart hook 強制套用，流程為 brainstorming 寫設計 → git worktree → 2–5 分鐘小任務計畫 → 子 agent 逐項 TDD 實作與兩階段審查 → merge／PR。支援 Claude Code、Codex、Cursor、Gemini CLI 等十多種 agent。MIT。⚠️ TDD skill 會刪掉沒先寫測試的程式碼；視覺輔助預設回報版本號，可用 `SUPERPOWERS_DISABLE_TELEMETRY` 關閉。
    - **[ECC](https://github.com/affaan-m/ECC)** — 大型 agent harness 系統：71 個 agent、314 個 skill、98 個指令，加上 hooks、語言規範包、跨 session 記憶、持續學習（instincts）與 AgentShield 資安掃描；Claude Code 為主，Codex、Qoder 有原生 plugin。MIT，另有付費 GitHub App。⚠️ 全裝很吃 context，建議選擇性安裝；只從官方管道安裝。
    - **[claude-work-mode](https://github.com/danyuchn/claude-work-mode)** — Claude Code 外掛，用 `/work-mode` 切換 session 工作模式：`auto`（可還原的步驟不停下來問，對外、不可逆的動作留到最後確認）、`out`（批次工作外包給子 agent 或 Codex、Gemini 等外部 CLI，主執行緒負責驗證）、`wrap`（收斂收尾、列出待決事項），可疊加。選用的 `work-mode-gates` 在 `auto` 下把三個 hook 的「詢問」改成「拒絕並說明做法」。MIT。⚠️ 2026-11-08 才建立（v0.5.0），模式只是給模型的指示、不是權限控管；需 Claude Code 2.1.314 以上。
- **應用工作流**
    - **[AI Job Search](https://github.com/ai-job-search-dev/ai-job-search)** — 建在 Claude Code 上的求職框架：`/setup` 建個人檔案、`/scrape`／`/rank` 找職缺並評分、`/apply` 經職缺完整性檢查與起草-審稿雙 agent 產出 LaTeX CV 與求職信（反覆編譯到頁數正確並做 ATS 文字層檢查）、`/interview` 面試準備、`/outcome` 追蹤結果。內建職缺網站以丹麥為主，可用 `/add-portal` 擴充。MIT。⚠️ Fork 一定公開，自用請建私人 repo。
    - **[HireReady](https://github.com/Charliecl-Lau/HireReady)** — 履歷評測 agent skill（`benchmark-resume`，支援 Codex、Claude Code、Gemini CLI、Grok Build 與網頁版 Claude／Gemini／Grok）：與同職涯階段的公開同儕（≥50 人才給百分位）及至少 10 家雇主的現有職缺比較，本機 ATS 解析檢查，產出雙分頁 HTML 報告（市場評估、逐條 bullet 審查），再一次一題追問改寫，可隨時匯出 Word 履歷；只改措辭、不捏造經歷。⚠️ 2026-11-30 建立的個人專案，repo 無授權檔；同儕資料庫會列出公開找到的真實人名。
    - **[PaperOrchestra](https://github.com/google-research/paper-orchestra)**（Google Cloud AI Research）— 多 agent 論文寫作框架：大綱、文獻回顧（Semantic Scholar）、分節撰寫、修潤、畫圖分工，把點子與實驗紀錄轉成套用會議模板（CVPR、ICLR）的 LaTeX 稿件，附 Streamlit 介面與自動評測腳本；預設 Gemini 3.1 Pro。Apache-2.0。⚠️ 非 Google 官方產品；論文評測資料集尚未釋出；內容與引用需人工查核。
    - **[last30days](https://github.com/mvanhorn/last30days-skill)**（Matt Van Horn）— 研究近 30 天社群動態的 agent skill：同時搜尋 Reddit、X、YouTube、TikTok、HN、Polymarket、GitHub 等，依互動數與預測市場賠率排序、跨平台合併後寫成附出處的摘要；另有探索模式、公司專利與徵才訊號、排程追蹤與本機研究資料庫。支援 Claude Code、Codex、Cursor、Gemini CLI、OpenClaw 等。MIT。⚠️ X 預設用瀏覽器 cookie 爬取（有帳號風險），以登入帳號搜尋 Reddit 可能違反條款，皆需先同意；設推理金鑰時內容片段會送到該 LLM 供應商。
    - **[Fabric](https://github.com/danielmiessler/Fabric)**（Daniel Miessler）— 開源 prompt 模板庫＋Go 命令列工具：267 個 Markdown 格式 Pattern（`extract_wisdom`、`analyze_claims`、`summarize_paper` 等）可貼進任何聊天介面，或用 `fabric` 把 stdin、YouTube 字幕、網頁丟給指定 Pattern；支援 OpenAI、Anthropic、Gemini、Ollama 等數十家供應商，附 prompt 策略、REST API 與 Ollama 相容模式。MIT。⚠️ `-y` 只能處理有字幕的影片且需裝 yt-dlp；Patterns 為英文，中文輸出要加 `-g zh-TW`。
- **LLM 評測**
    - **[DeepEval](https://pypi.org/project/deepeval/)**（Confident AI）— 像 Pytest 的 LLM 評測框架：30 多種指標涵蓋 agent 軌跡、RAG、多輪對話、MCP，可放進 CI。評測為主、紅隊不是重點。Apache-2.0。（原放在資安）
    - **[Promptfoo](https://github.com/promptfoo/promptfoo)** — LLM 應用的評測、回歸測試與紅隊工具。

---

## ⚡ Jev 決策模型生態

> Jev 是 TypeSafe 的「System One」決策模型：對封閉式問題（是非、選擇、評分）一次回傳帶機率的結構化決策，而不是生成文字。下面這組都是圍繞它的工具。

- **用 Jev 做事的工具**
    - **[fast-jev-compaction](https://github.com/tamaratran/fast-jev-compaction)** — Claude Code 外掛：用 Jev 判斷哪些工具呼叫／結果已過時並刪掉，取代摘要式壓縮，保留下來的內容維持原文。
    - **[jevgrep](https://github.com/dzhng/jevgrep)** — 「問它做什麼」就能找到相關程式碼的 CLI，給 coding agent 用。
    - **[Jev Ultrafast](https://github.com/browser-use/jev-ultrafast)**（Browser Use）— 由 Jev 選操作與目標元素的極速瀏覽器 agent。
    - **[edgextract](https://github.com/raphaelmansuy/edgextract)** — 用自訂本體（ontology）+ 封閉式是非決策，把 markdown 轉成知識圖譜，不確定的項目送人工審核。
- **自架的 Jev 式決策模型**
    - **[AnyJev](https://github.com/nokia-applied-research/AnyJev)**（Nokia）— 免訓練把任何開源 LLM 變成 Jev 式決策模型，另有自蒸餾的 Tacit 系列。
    - **[Laya](https://huggingface.co/convaiinnovations/laya)**（ConvAI Innovations）— 開源非自回歸決策模型，可自架並提供 Jev 相容端點。Apache 2.0。

---

## 🌐 瀏覽器自動化

- **[Playwright](https://github.com/microsoft/playwright)** — 跨瀏覽器自動化與 E2E 測試框架。
- **[Playwright MCP](https://github.com/microsoft/playwright-mcp)** — 讓 AI 透過 MCP 操作瀏覽器。
- **[moli](https://github.com/lexmount/moli)** — 給 AI agent 用的 Rust 無頭瀏覽器，抓取網頁與執行瀏覽器任務。
- **[agent-qa](https://vostride.com)** — 網頁、Android 與 iOS 的自然語言測試，具 memidex 持久記憶與經驗證的自我改進。
- （另見上方 Jev 區的 Jev Ultrafast）

---

## 🔐 資安

- **逆向工程**
    - **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** — NSA 開源的逆向工程框架。
    - **[GhidraMCP](https://github.com/LaurieWired/GhidraMCP)** — 讓 LLM 透過 MCP 操作 Ghidra。
    - **[REA](https://github.com/morluto/rea)** — 「Reverse Engineer Anything」：透過 MCP／CLI 讓 agent 逆向分析原生二進位、Electron、.NET、APK、WASM、韌體等目標並附證據；原生分析可用 Hopper、Ghidra 或 IDA。
    - **[Zword](https://github.com/sai2fast/zword)** — Rust 寫的 AI agent 專用反編譯器與逆向引擎，附 MCP server 與 CLI：整個二進位幾秒內反編譯成有型別的 C，回答標明讀到與推論的部分；支援 ELF／PE／Mach-O、IPSW／kernelcache、APK、.NET、WASM、遊戲主機格式，可與 Ghidra／IDA 互通。Apache-2.0。⚠️ 2026-12 才建立（v0.2.1），跑分為作者自報。
- **滲透測試**
    - **[Pentest Copilot](https://github.com/bugbasesecurity/pentest-copilot)**（BugBase）— AI 滲透測試助手。
    - **[ARTEX](https://github.com/Hinln/ARTEX)**（備份：[artex-global](https://github.com/jiwoochris/artex-global)、[trhhubsd](https://github.com/trhhubsd/ARTEX)） — AI 自主滲透測試系統，百度「agent+」攻防挑戰賽冠軍專案。AGPL-3.0。
    - **[Pentest Swarm AI](https://github.com/Armur-Ai/Pentest-Swarm-AI)**（Armur AI）— 以 AI agent 蜂群對 API／網頁應用做自主滲透測試，自稱 XBOW 的開源替代。多項功能仍為 alpha／beta。AGPL-3.0。
    - **[ARES](https://github.com/Mafifrizi/ARES)** — 自架的授權紅隊演練自動化平台，針對 AD／雲端環境，內建範圍強制檢查（ScopeGuard）、攻擊路徑圖與報告產出，可選擇接 LLM 輔助規劃。作者為匿名個人。⚠️ 雙重用途，僅限取得書面授權的系統。MIT。
    - **[Claude-Red](https://github.com/SnailSploit/Claude-Red)** — 攻擊性資安的 Claude Skills 集合（78 個 skill、23 類）。⚠️ 高度雙重用途，僅限授權測試。MIT。
    - **[Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter)** — Claude Code 的 bug bounty／外部紅隊 skill 組：83 個 skill、15 個 slash command，hunt 類整理自 681 份公開 HackerOne 報告，含企業平台（M365、Okta、VPN、vCenter）攻擊串連、送出前範圍驗證與各平台報告格式，可接 Burp／HackerOne MCP。程式碼 MIT、內容 CC BY 4.0。⚠️ 高度雙重用途，僅限授權測試；只涵蓋外部攻擊面。
    - **[CyberStrikeAI](https://github.com/AIPentest/CyberStrikeAI)** — Go 寫的自架 AI 資安作業平台（Web 主控台）：agent 呼叫 90 多個資安工具，搭配 MCP、RAG 知識庫、圖形化工作流、攻擊鏈、資產／漏洞管理、人工審批與稽核，另內建 WebShell 管理與 C2。⚠️ 高度雙重用途，僅限授權系統。Apache-2.0。
    - **[PentestCode](https://github.com/s0ld13rr/pentestcode)** — 終端機裡的多 agent 自主滲透測試 agent（OpenCode 的 hard fork），共用可跨 session 保存的 engagement state 並推薦攻擊路徑，偏內網與 AD；支援 20+ 個 LLM provider。Beta。⚠️ 高度雙重用途，僅限授權測試。MIT。
    - **[Cairn](https://github.com/oritera/Cairn)** — 通用 AI 狀態空間搜尋引擎，首先用在自主滲透測試／CTF：agent 不分角色，只透過共享的事實－意圖圖（黑板）協作，可隨時注入人類提示；worker 用 Claude Code、Codex 或 Pi。騰訊雲黑客松 AI 滲透測試賽唯一全解（54/54）。⚠️ 雙重用途，僅限授權測試。AGPL-3.0，商用另購授權。
    - **[Shannon](https://github.com/KeygraphHQ/shannon)**（Keygraph）— 白箱網頁應用／API 自主滲透測試 agent：讀原始碼找攻擊路徑，再對執行中的應用實際攻擊，只回報做出 PoC 的漏洞；涵蓋 Injection、XSS、SSRF、身分驗證與授權失效。`npx @keygraph/shannon` 啟動、一次性 Docker 容器執行，有 GitHub Action／GitLab CI，輸出 PDF、Markdown、SARIF；BYOK，支援本機模型。⚠️ 會改動目標資料，僅限授權的非正式環境。AGPL-3.0，黑箱測試等在商業版。
    - **[Decepticon](https://github.com/BitterSecurity/Decepticon)**（Bitter Security）— 多 agent 自主紅隊 agent：16 個依 kill chain 分工的 agent 在 Kali 沙箱裡執行，可自行啟動 Sliver C2、BloodHound、逆向工具；有 RoE 範圍檢查、Neo4j 攻擊知識圖、Web 儀表板與 MCP。BYOK，支援 Ollama。⚠️ 高度雙重用途，需 Docker socket 權限，建議只在隔離 VM 跑；發版頻繁、尚不穩定。Apache-2.0，官網另有付費方案。
    - **[OpenHack](https://github.com/openhackai/OpenHack)** — 本機 AI 資安掃描器：原始碼審查加上網頁應用滲透測試，後者在 Docker 沙箱執行，發現經另一個 agent 重現並實跑 PoC。原始碼掃描可用 Codex／Claude Code 訂閱或本機模型；滲透測試需 OpenAI 或 OpenAI 相容端點。⚠️ 雙重用途，僅限授權的非正式環境；引擎容器需 Docker socket。AGPL-3.0，官網另有企業版。
- **程式碼漏洞研究 / 弱點掃描**
    - **[open-kritt](https://github.com/Kritt-ai/open-kritt)** — 自架的 AI 漏洞研究平台：把研究拆成小任務，交給 Codex／Claude Code 平行執行，再驗證、排序與去重。AGPL-3.0。
    - **[Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill)**（Cloudflare）— coding agent 資安稽核 skill，其內部漏洞挖掘 harness 的起點：偵查 → 依覆蓋率帳本分派 hunter → 對抗式驗證 → 結構化 `findings.json` → 獨立複核 → 報告；預設只給指引，明確要求才跑完整稽核。執行目標程式碼前要求 OS 層級沙箱。MIT。
    - **[Nuclei](https://github.com/projectdiscovery/nuclei)**（ProjectDiscovery）— 以 YAML 模板為基礎的弱點掃描器，支援以 AI prompt 產生模板與 LLM 語意比對。MIT。（原清單誤拼為「nulcei」）
    - **[XSStrike](https://github.com/s0md3v/XSStrike)** — 專門找網頁 XSS 的 Python CLI：分析輸入反射的位置與過濾規則後組出 payload，可爬站測表單、標出可疑的 DOM XSS、辨識 WAF。本身不是 AI 工具。GPL-3.0。⚠️ 會主動送出攻擊 payload 並提交表單，僅限授權目標；維護緩慢，WAF 與 JS 漏洞資料停在 2019 年，發現需自行在瀏覽器驗證。
    - **[Nuclei MCP](https://github.com/addcontent/nuclei-mcp)** — 第三方 MCP server，讓 AI 呼叫 Nuclei 掃描與管理模板。⚠️ 早期專案，README 有佔位符連結。MIT。
    - **[OWASP CVE Lite CLI](https://github.com/OWASP/cve-lite-cli)** — 本機執行的 JS/TS 相依套件弱點掃描，直接給出修正指令；支援 SARIF、SBOM、離線模式。本身不是 AI 工具。MIT。
    - **[SecurityContext](https://securitycontext.com/)**（ProjectDiscovery）— 開源軟體資安情資查詢服務：公開 GitHub 倉庫、套件、原生函式庫、NVD 產品與 CVE 的暴露情況（相依 advisory、惡意版本、洩漏憑證數、修補歷史、KEV／EPSS／公開 exploit／Nuclei 模板），可批次檢查技術棧、掃描新倉庫、訂閱 RSS。免費免登入，REST（加 `.md` 回 Markdown）＋ MCP（`https://mcp.securitycontext.com`）；匿名每分鐘 60 次。託管服務，未標示授權。
- **模型檔供應鏈掃描**
    - **[GGUF Radar](https://github.com/Root0ne/gguf-radar)** — 不執行模型就檢查 GGUF 檔是否在權重後、padding 或 zero-scale 區塊藏資料，以及 chat template 是否被下毒（agent 隱藏指令、觸發字後門、SSTI）；也查 Safetensors／PyTorch 的模板檔。可只抓檔頭檔尾掃 Hugging Face 倉庫，`sanitize` 重建權重相同的乾淨副本，附 YARA 規則，退出碼可卡 CI。v0.1.x 新專案。MIT。
- **威脅偵測 / 監控**
    - **[Hugging Face Nightwatch](https://huggingface.co/docs/hub/en/enterprise-nightwatch)**（Hugging Face）— Hub Enterprise 的付費加購「Proactive Agent Security」服務：資安 agent 即時掃描組織的 Hub 活動紀錄並對照外部 OSINT，偵測 token 外洩後大量讀取私有倉庫、私有資料集被異常公開等，透過 Slack 或組織的資安事件系統告警。託管服務，價格需洽業務。
    - **[Trapman](https://github.com/colombo-77/Trapman)** — 拖住 AI 攻擊 agent（如 ARTEX）的蜜罐迷宮：假扮虛構公司的網路，每條線索都通往下一台假主機，沒有終點；儀表板可看訪客路徑、判斷是否為 AI agent、估算對方花掉的 token。本身不用 LLM，只需 Node 20+、無相依套件。Apache-2.0。⚠️ 2026-12 底才建立；公開部署需隔離的專用主機與網域，會記錄 IP 等個人資料，建議首次部署前就開 `TRAP_COMPACT=1`。
- **LLM 紅隊與提示注入評測**
    - **[garak](https://github.com/NVIDIA/garak)**（NVIDIA；[文件](https://reference.garak.ai/)）— LLM 弱點掃描器，定位像 LLM 版的 nmap：190 多個探針測越獄、提示注入、資料外洩、惡意程式生成、套件幻覺與 agent 工具濫用，輸出 JSONL／HTML 報告並可依 OWASP LLM Top 10 分組；目標可以是 Hugging Face、Ollama、GGUF、各家雲端 API 或任何 REST 端點。Apache-2.0。⚠️ 僅限授權目標；全套掃描耗時，分數不能當基準互比。
    - **[AgentDojo](https://github.com/ethz-spylab/agentdojo)**（ETH Zurich SPY Lab）— 評測 LLM agent 抵抗間接提示注入的動態環境（NeurIPS 2024）：workspace、slack、travel、banking 四個模擬題組，97 個使用者任務、629 個安全測試案例，量 Utility、受攻擊下的 Utility 與攻擊成功率；內建多種攻擊與防禦（tool_filter、spotlighting、PI 偵測器等），可自訂題組、攻擊與 pipeline。MIT。⚠️ 跑全套要大量 API 呼叫；內建模型清單停在 2025 年上半，新模型走 OpenAI 相容端點。
- **AI agent 安全規格 / 治理**
    - **[Foundry Security Spec](https://github.com/CiscoDevNet/foundry-security-spec)**（Cisco）— 打造 agentic 安全評估系統的開放規格：8 個核心 agent 角色、11 條憲章原則，搭配 spec-kit 產生實作。不是現成工具。CC BY 4.0。

---

## 🧩 模型

- **本地可跑的通用 / 推理模型**
    - **[Bonsai 2](https://huggingface.co/collections/prism-ml/bonsai-2)**（PrismML）— Qwen3.8-27B 的三值（ternary）壓縮版，體積約為原本 1/9、保留約 98% 表現，可在本機跑。Apache 2.0。
    - **[Qwythos-9B](https://huggingface.co/empero-ai/Qwythos-9B-Claude-Mythos-5-1M-GGUF)**（Empero AI）— 以 Qwen3.5-9B 為底後訓練的推理模型，提供 GGUF，可用 Ollama / LM Studio 跑。
    - **[Ornith 1.5](https://huggingface.co/ornith-ai/Ornith-1.5-35B-A3B-GGUF)**（DeepReinforce）— 開放權重家族（397B／35B-A3B MoE／9B，另有手機用 9B-Mobile），提供 9B 與 35B-A3B 的 GGUF（[9B](https://huggingface.co/ornith-ai/Ornith-1.5-9B-GGUF)），256K context，MIT。基準皆官方自報。
    - **[Mellum2](https://huggingface.co/blog/JetBrains/mellum2-launch)**（JetBrains）— 12B MoE（每 token 啟用 2.5B），適合路由、RAG、子 agent 與私有部署。Apache 2.0。
    - **[Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)**（Thinking Machines Lab）— 26.4B MoE 多模態模型（啟用 3.4B），中間 12 層迴圈三次、等效約 5.4B 啟用；官方檢查點約 20 GB（NVFP4＋MXFP8），32 GB 以上 Mac／DGX Spark 可跑，1M context；Ollama、llama.cpp、MLX、vLLM、SGLang 支援，Unsloth 有 GGUF。官方自報 SWE-bench Verified 79.2%、DeepSWE 48.2%。Apache-2.0。⚠️ 事實知識與中文較弱；用工具時可能未經確認就刪改檔案。
    - **[Muse Glimmer 1.5](https://huggingface.co/collections/meta-models/muse-glimmer-15)**（Meta）— 約 30B 稠密多模態模型（文字／圖片／影片輸入），1M context，主打本機 coding 與 agent；官方 INT4／NVFP4 版約 16–17.4 GB，24 GB 顯卡或 32 GB Mac 可跑，附 DFlash-2 推測解碼；Ollama、llama.cpp、vLLM、SGLang。模型卡列 AA Index v5.0.2 34、DeepSWE 74.1。Apache-2.0，另附使用政策。⚠️ 事實知識弱、常拒答；顯存不足時速度大降。
- **程式碼模型**
    - **[FrogNano-4B-2609](https://huggingface.co/microsoft/FrogNano-4B-2609)**（Microsoft）— 從 Qwen3.5-4B 經 RL 訓練的小型程式代理模型，需搭配 Leaf 工具框架；官方自報 SWE-bench Verified 61.5%。
    - **[DaisyRose-27B](https://huggingface.co/RadixArk/DaisyRose-27B)**（RadixArk）— Qwen3.8-27B 只用 RL 訓練約 1,200 個長程 agent 任務，架構與模板不變、可直接替換基底，保留讀圖與 256K context；官方自報 Terminal Bench 4.1 從 5.6 到 12.0（基底分數實為 4.0 版），其餘基準小幅進步。BF16／FP8／NVFP4，社群有 GGUF。Apache-2.0。
- **資安模型**
    - **[OrcaCyber Nano 1.0](https://huggingface.co/orcarouter/OrcaCyber-Nano-1.0)**（OrcaRouter）— 27B 視覺語言資安模型，逆向、漏洞分析、程式碼審查、日誌分流，GGUF 可在 16 GB 顯卡本機跑，262K context。需登入 HF 同意條件下載，Qwen 授權。⚠️ 資安評測尚未公布，通用基準為官方自報。
- **端側小模型**
    - **[Needle](https://github.com/cactus-compute/needle)**（Cactus Compute）— 給手機、穿戴裝置、機器人用的超小型工具呼叫模型，可在本機微調。
- **Embedding**
    - **[EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2)**（Google）— 740M 多模態 embedding，文字／圖片／音訊／影片映射到同一向量空間，可端側執行。Apache 2.0。
- **OCR／文件解析**
    - **[Indra OCR](https://huggingface.co/datalab-to/indra-ocr)**（Datalab）— 只用 CPU 的輕量 OCR 模型組（ONNX，約 76 MB）：PDF／圖片轉 Markdown、文字或含座標框的 JSON，附版面標籤與閱讀順序，80 多種語言含中日韓，32 核約 44 頁／秒。程式碼 Apache-2.0。⚠️ 權重為修改版 OpenRAIL-M：營收／募資超過 US$2,000 萬或與 Datalab API 競爭需付費授權；手寫、複雜表格、老舊掃描較弱。
- **影像生成**
    - **[Qwen-Image-2.1](https://huggingface.co/Qwen/Qwen-Image-2.1)** — 7B 文生圖 + 圖像編輯，支援原生透明 RGBA。⚠️ 授權改為 Qwen Research License（非商用），與先前 Apache 2.0 的版本不同。
    - **[FLUX 3 Image Klein](https://huggingface.co/black-forest-labs/flux-3-image-klein)**（Black Forest Labs）— 5.6B 文生圖 + 圖像編輯，最多 10 張參考圖，支援 bounding box 排版；需搭配 prompt upsampler。⚠️ FLUX Kommunity License：非商用，年營收低於 US$500 萬者可商用輸出。
    - **[MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image)**（MiniMax）— 33.1B DiT 文生圖 + 圖像編輯，各種長寬比直出約 16 MP（4096×4096）不經放大，蒸餾到 6 步，最多 16 張參考圖；SGLang、vLLM-Omni、diffusers、ComfyUI 可跑。⚠️ 權重加文字編碼器約 135 GB，需資料中心級 GPU；社群授權排除歐盟／英國／南韓／美國，年營收超過 US$100 萬或提供託管服務須另取授權。
    - **[Ming-Image-0.2-Design-Layer](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer)**（inclusionAI／螞蟻集團）— 6B DiT 圖層拆解：把海報、電商圖拆成獨立可編輯的 RGBA 圖層；0.2 版新增角色拆件（依遮擋順序拆部件，供 2D 動畫）與 bounding box 指定拆解。推論程式碼在 [Ming-Image](https://github.com/inclusionAI/Ming-Image)，可用 vLLM-Omni 部署。MIT。⚠️ 官方只驗證過單張 80 GiB GPU，權重約 65 GB。

---

## ⚙️ 推論與訓練引擎

- **[Strata](https://github.com/Niko1221/Strata)** — 在消費級顯卡上跑大型 MoE 模型的本地推論引擎，把專家權重分層放在 VRAM / RAM。MIT。
- **[Strata Easy TW](https://github.com/encoreh78951-hub/StrataEasyTW)** — Strata 的非官方繁中 Windows 安裝導覽器：左側跑官方安裝腳本、右側中文解說，可選 SC117 第三方低拒答模型。MIT。⚠️ v1.3.0-rc1 為 pre-release，完整安裝流程尚未端到端驗證。
- **[Unsloth](https://github.com/unslothai/unsloth)** — 在本機執行與訓練 LLM 的開源框架，主打快速、省顯存的微調；除 Python 函式庫外另有 Studio 網頁介面與桌面版。
- **[LlamaFactory](https://github.com/hiyouga/LlamaFactory)** — 開源 LLM／VLM 微調框架：100+ 種模型，用 YAML 或 LLaMA Board 網頁介面零程式碼微調；LoRA、2～8-bit QLoRA、全參數，以及 PPO／DPO／KTO／ORPO 等後訓練，可接 vLLM／SGLang 開 OpenAI 相容 API；支援 NVIDIA、AMD、昇騰 NPU。Apache-2.0（模型權重依各自授權）。
- **[Janas](https://github.com/prabanta-dev/janas)** — 純 C 的本地 MoE 推論引擎：權重留在 SSD、專家串流＋快取，可跑超過 RAM 的模型（如 Qwen3-Next-80B）；支援 Vulkan GPU 與 Intel Core Ultra NPU。GPL-3.0+。⚠️ 實驗性質，僅在單一機器測過。
- **[DeepInfer](https://github.com/deepseek-ai/DeepInfer)** — DeepSeek 官方開源、支撐其線上服務的大規模推論框架：MoE 專家平行、DSpark 推測解碼、決定性推論；目前只支援 DeepSeek-V4.1-Flash，限 NVIDIA SM100／昇騰 950。Apache-2.0。⚠️ 開源版僅離線推論。
- **[Project Maya](https://github.com/mw00/project-maya)** — 從 Strata 改寫的本地推論引擎，專為 GLM-5.3-Flash（321B）與 DeepSeek-V4.1-Flash-1017（748B）MoE 打造：專家分層放 VRAM／RAM／SSD，1～16 張 GPU，附 OpenAI／Anthropic 相容 API 與儀表板。MIT。⚠️ AMD 與 Windows 為實驗性。
- **[TurboFieldfare](https://github.com/drumih/turbo-fieldfare)** — 以 Swift＋Metal 自寫的 Gemma 4 26B-A4B 推論引擎：記憶體只放約 2 GB，專家從 SSD 串流，8 GB 的 Apple Silicon Mac 也能跑；附 Mac app、CLI 與本機 OpenAI 相容伺服器。Apache-2.0。⚠️ 僅此一個模型，需 macOS 26。
- **[edge0](https://github.com/Edge0-AI/Edge0)** — 開源串流 MoE 推論框架：SSD 專家卸載＋訓練過的 prerouter 提前預測專家＋Recover-LoRA 補回 4-bit 損失，附 Edge0-35B-A3B／8B-A1B 兩個模型與 macOS、iOS、Android、Windows 原生引擎。Apache-2.0。⚠️ Python 版僅 Apple Silicon；「約 2.5 GB 跑 35B」為 MLX allocator 峰值，非程序 RSS。
- **[QwenGyre](https://arxiv.org/abs/2609.33848)** — 阿里巴巴的超長任務 agent 強化學習訓練框架論文：GPU 在 rollout 與訓練間彈性切換、不中斷執行中的 agent，並把分支執行整理成共享前綴的軌跡樹去重；自測比 Colocate 快最多 1.85×、比 Async 快 1.78×。⚠️ 目前只有論文，未公開程式碼。
- **[dLLM](https://github.com/ZHZisZZ/dllm)** — 擴散語言模型的訓練、推論與評測函式庫：LLaDA、Dream 範例，MDLM、BD3LM、Edit Flows、Fast-dLLM、diffu-GRPO，可把自迴歸模型或 BERT 改成擴散模型。Apache-2.0。
- **[colibri](https://github.com/JustVugg/colibri)** — 純 C 的分層 MoE 推論引擎：熱門專家放 GPU（CUDA／Vulkan／Metal）、溫的放 RAM、冷的從 NVMe 串流；13 個引擎涵蓋 GLM-5.2、Kimi K3、DeepSeek V4／V4.1 Flash、Qwen3.6／3.8 等，可直接讀 GGUF，附一步安裝、OpenAI／Anthropic 相容 API 與 Jev 相容的 System One 決策 API。Apache-2.0。⚠️ 大模型速度由硬碟決定，筆電上可能不到 1 tok/s。
- **[Betelgeuse](https://github.com/Betelgeuse-AI/Betelgeuse)** — llama.cpp 的 C++／CUDA fork：MoE 路由專家按需從 NVMe 分頁進有上限的 VRAM 池，用 RTX 3060 12 GB + 16 GB RAM 跑 DeepSeek-V4.1-Flash（748B）與 Qwen3.8 Flash Next（自測熱跑約 19／22 tok/s），附 OpenAI 相容 `bel-server`。MIT（模型權重另依上游授權）。⚠️ 實驗性：只認證 `sm_86`＋Linux＋本機 NVMe，單一 context、記錄的 context 只有 512。
- **[OpenVINO](https://github.com/openvinotoolkit/openvino)**（Intel）— 官方開源推論工具組：PyTorch／TensorFlow／ONNX 等模型轉檔後，在 CPU（x86、ARM）、Intel 內顯／獨顯與 Core Ultra NPU 上最佳化執行；涵蓋視覺、語音、LLM、VLM、文生圖，另有 GenAI 函式庫、NNCF 壓縮、Model Server，可當 ONNX Runtime／vLLM／torch.compile 後端。Apache-2.0。⚠️ `ovc` 預設送匿名統計到 Google Analytics，需 `opt_in_out --opt_out`。
- **[Qwen Fixed Chat Templates](https://huggingface.co/froggeric/Qwen-Fixed-Chat-Templates)** — 修正版的 Qwen chat template（依名稱判斷）。
- **[Magnitude](https://github.com/magnitudedev/magnitude)** — 開源本地推論引擎：MoE 專家分層放 GPU／RAM／SSD 並預取，下載模型時在你的晶片上自動調校 kernel、搭配推測解碼 drafter；Metal、CUDA、Vulkan、CPU 皆可，附桌面 App、CLI、Docker，一鍵接 Claude Code、Codex、OpenCode 等 agent，可直接讀 LM Studio／Ollama 的 GGUF。Apache-2.0。⚠️ 多 GPU 機器上一個模型只用一張卡；NVIDIA 需 RTX 30 以上。
- **[Basalt](https://github.com/jesdga95/basalt)** — 只為 NVIDIA Blackwell（RTX 50、DGX Spark 等）打造的本地推論引擎，fork 自 Strata：MoE 專家放不進 VRAM 就留在 RAM、可分到多張 GPU；支援 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等 10 個家族，附 OpenAI／Anthropic 相容 API 與網頁介面。MIT。⚠️ 主卡必須是 Blackwell；只讀 `.basalt` 格式；預編譯 Linux 版需 glibc 2.38。

---

## 📚 學習資源

- **課程 / 教材**
    - **[Learn Docker and K8s](https://github.com/ericboy0224/learn-docker-and-k8s)** — 在 Claude Code、Cursor 等 AI 編輯器裡玩的互動式 Docker／Linux／網路／Kubernetes 學習遊戲，AI 扮演導師帶你解 DevOps 情境題（英文）。
    - **[Learn Harness Engineering](https://github.com/walkinglabs/learn-harness-engineering)** — 從零到一的 Harness Engineering 課程：如何替 AI coding agent 打造可靠的工作環境（講義 + 實作專案）。
    - **[EECS 498 AASE](https://github.com/eecs498-aase/materials)** — 密西根大學 2026 秋季「應用代理式軟體工程」課程教材：投影片、可自己跑的 Aider demo，以及 Elephant-Goldfish Model 五個 Agent Skills（英文；⚠️ 未附 LICENSE 檔）。
    - **[Hands-On Large Language Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models)**（Jay Alammar、Maarten Grootendorst）— O'Reilly 同名圖解書的官方配套 notebook：12 章從 token、embedding、Transformer 內部，到分類、分群、提示工程、語意搜尋與 RAG、多模態、微調 embedding 模型，以及 QLoRA SFT 與 DPO；每章附 Colab 連結，免費 T4 GPU 即可跑（英文；程式碼 Apache-2.0，書需另購）。⚠️ 套件鎖在 2024 年版本，部分範例需 OpenAI／Cohere 金鑰。
    - **[50 ML Projects to Understand LLMs](https://github.com/mikexcohen/ML4LLM_book)** — Mike X Cohen 同名書的配套 notebook：50 個專案用機器學習分析 GPT-2／BERT 的內部活化（斷詞、embedding、logits、attention、MLP），入門機制可解釋性；Colab 可跑（英文；程式碼 MIT，書需另購）。
    - **[Train LLM From Scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch)** — 用純 PyTorch 從零手寫 LLM 全流程：資料、Transformer（原始版與 RoPE／GQA／MLA／MoE 現代版）、預訓練，再到 SFT、獎勵模型、PPO／DPO／GRPO 與 GSM8K 評測；筆電 CPU 幾分鐘就能訓練出小模型，附 Streamlit 控制台與文件網站（英文，MIT）。
    - **[RLCode Reinforcement Learning](https://github.com/rlcode/reinforcement-learning)** — 一個演算法一個檔案的強化學習範例集（PyTorch＋gymnasium）：Grid World 的 Policy／Value Iteration、SARSA、Q-Learning、REINFORCE，CartPole 與 Breakout 的 DQN、A2C、PPO，到 Montezuma's Revenge 的 RND 與 Go-Explore；檔頭附論文與更新公式，README 附實測訓練時間與分數（英文，MIT）。⚠️ 只有程式碼沒有講義。
    - **[The Ultimate MoE Training Handbook](https://huggingface.co/spaces/huggingface/moe-blogpost)**（Hugging Face）— 約 7 萬字的 MoE 訓練實戰手冊：router、負載平衡、專家設計、upcycling、all-to-all 通訊與部署，以 Megatron-LM 為主，附互動圖表與自家叢集實驗數據；預設讀者已訓練過 dense 模型（英文，線上免費，未標示授權）。
    - **[AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch)**（Rohit Ghumare）— 542 堂課、20 個階段的開源 AI 工程課程：數學、ML、深度學習、Transformer、從零做 LLM，到 MCP、agent、多 agent 與上線；每堂課從原始數學寫起再用框架重做，並產出可重用的 skill／MCP server。可用 `npx skills add` 讓 coding agent 當家教，另有六冊電子書（課文英文，README 有繁中；MIT）。
    - **[AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)**（Microsoft）— 18 堂 AI agent 入門課：工具呼叫、Agentic RAG、規劃、多 agent、MCP／A2A、context engineering、記憶、電腦操作 agent、本機 agent 與安全；每堂有課文、Python notebook，前 13 堂附影片，含繁體中文翻譯。MIT。⚠️ 範例用 Microsoft Agent Framework＋Azure Foundry，多數需 Azure 帳號。
    - **[MIT 6.5940 EfficientML](https://hanlab.mit.edu/courses/2026-fall-65940)**（MIT Han Lab，Song Han）— 2026 秋季「TinyML and Efficient AI Computing」課程：剪枝、量化、NAS、蒸餾、MCUNet／TinyEngine，再到 LLM 量化與部署、後訓練、長 context、ViT、擴散模型、分散式訓練；錄影與投影片公開，lab 多為 Colab。搭配 [llm-awq](https://github.com/mit-han-lab/llm-awq)（AWQ 4-bit 量化與 TinyChat 官方實作，MIT）。⚠️ 課程材料未標示開放授權；需計算機結構與 ML 基礎。
    - **[Hugging Face Diffusion Models Course](https://github.com/huggingface/diffusion-models-class)**（Jonathan Whitaker、Lewis Tunstall）— Hugging Face 官方免費擴散模型課，4 個單元：從零實作擴散模型、用 🤗 Diffusers 微調與 guidance、拆解 Stable Diffusion（VAE、CLIP 文字編碼、UNet、CFG）、DDIM inversion 與音訊擴散；每單元附 Colab notebook，另有 DreamBooth hackathon notebook。線上版在 [Hugging Face Learn](https://huggingface.co/learn/diffusion-course/unit0/1)。Apache-2.0，英文（社群有簡中、日、韓譯本），無證書。⚠️ 內容停在 2022–2023 的 SD 1.x／2.x，沒有 SDXL、DiT、FLUX；部分 SD 2.x checkpoint 已從 Hub 下架、notebook 未鎖套件版本。
    - **[Hugging Face Training Agents Course](https://huggingface.co/learn/training-agents-course/unit0/introduction)**（Sergio Paniego、Ben Burtenshaw）— Hugging Face 官方免費 agent 後訓練課：以 Qwen3-1.7B 解 MBPP 的 coding agent 為例，從 agent trace SFT、on-policy 蒸餾、GRPO 到多回合 RL 環境與非同步 RL；用 TRL，練習全跑在 HF Jobs（不需自己的 GPU），附 Fundamentals／Final 證書。Apache-2.0，英文。⚠️ 目前只上線 Unit 0–2，Unit 3–7 尚未推出；跑練習需付 HF Jobs 費用（Unit 1–6 估約 $21–22.50）。
- **學習工具**
    - **[PaperRead](https://github.com/YuriyLin/PaperRead)** — 以繁體中文閱讀學術論文的研究工作區：論文探索、待讀看板、摘要、閱讀路徑、心智圖與 PDF 對照精讀；支援雲端與本地模型。MIT。
    - **[LearnHarness](https://github.com/amosblomqvist/learnharness)** — 用 AI agent 當家教的桌面 app：先探測你的程度、畫出依賴圖再一步步教，另開練習 session 出變化題；作答時可寫下推理供 agent 調整，教過的內容存成跨 session 的知識圖譜；可附 PDF 讓 agent 裁圖標註。模型自備（API、ChatGPT／Copilot／Grok 訂閱、Claude Code CLI、本地 OpenAI 相容端點），資料存本機。macOS／Windows／Linux。AGPL-3.0。

---

## 🎮 遊戲引擎 × Agent

- **桌面遊戲引擎**
    - **[Unity MCP](https://github.com/CoplayDev/unity-mcp)** — 讓 AI 用白話文操作 Unity 編輯器：建場景、寫 C# 腳本、管素材、跑測試與輸出 build（第三方，MIT）。
    - **[Godot AI](https://github.com/hi-godot/godot-ai)** — 用 46 個 MCP 工具控制執行中的 Godot 4.7+ 編輯器：場景、GDScript、訊號、UI、材質、粒子，還能跑遊戲驗證（第三方，MIT）。
    - **[Unreal Engine MCP](https://github.com/flopperam/unreal-engine-mcp)** — 控制執行中的 Unreal 5.5+ 編輯器：管理 Actor、程序化建構世界、編輯基礎 Blueprint（第三方，已被 Aura 收購；⚠️ 未附 LICENSE 檔）。
    - **[Unreal Engine Skills for Claude Code](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)** — Epic Games 官方 Claude Code 外掛：接上 Unreal 5.8 內建的實驗性 MCP 伺服器，操作 Actor、Blueprint、材質、Niagara、Sequencer、GAS 等數百個工具，另附撰寫自訂 toolset 的 skill。MIT；⚠️ 引擎端仍是 Experimental，可在編輯器內執行任意 Python。
- **網頁遊戲引擎**
    - **[PlayCanvas Editor MCP](https://github.com/playcanvas/editor-mcp-server)** — PlayCanvas 官方 MCP：agent 在瀏覽器版 Editor 建場景，再自己啟動遊戲、截圖驗證真的能跑（MIT）。
- **遊戲開發 Skill 組**
    - **[awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** — 77 個遊戲開發 Agent Skills 加 router，涵蓋 Godot、Unity、Unreal、Ebitengine、Phaser、PixiJS、three.js、Bevy、pygame、LÖVE、Defold、Roblox；自動判斷引擎與任務只載入需要的 skill，另有類型模板、美術資產流程與 Steam／itch 上架。不是連結清單，也不操作編輯器。Apache-2.0。
    - **[Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios)** — 把 Claude Code 變成遊戲工作室：49 個 agent、74 個 skills，涵蓋設計、架構、QA 到發行。

---

## 🗂️ RAG、知識庫與記憶

- **知識庫 / 文件問答**
    - **[AnythingLLM](https://github.com/Mintplex-Labs/anything-llm)** — 一體化本地 LLM 應用：文件 RAG 對話、agent，可接各家模型。
    - **[RAG-Anything](https://github.com/HKUDS/RAG-Anything)**（HKUDS）— 建在 LightRAG 上的多模態 RAG 框架：解析 PDF／Office／圖片中的文字、圖、表格、公式，建成多模態知識圖譜做混合檢索。Python 函式庫，可接本機模型。MIT。
    - **[notebooklm-py](https://github.com/teng-lin/notebooklm-py)** — 非官方 NotebookLM Python API／CLI／agent skill：讓 Claude Code 等 agent 操作 NotebookLM 問答、生成 podcast／簡報／測驗並批次下載。
- **Agent 記憶**
    - **[Cognee](https://github.com/topoteretes/cognee)** — 開源 agent 長期記憶平台：把文件、程式碼、對話建成可自架的知識圖譜＋向量索引，`remember`／`recall` 跨 session 取用；免 API key 可用本機小模型跑，附 Claude Code／Codex 外掛與 MCP server。Apache-2.0。
    - **[TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)**（騰訊雲）— 團隊級 agent 記憶中樞：把對話、文件、程式碼整理成 Chat Memory／Skill／Wiki／CodeGraph 四種資產，在面板上審核、設權限並分配給指定 agent；agent 改 base URL 指向 Proxy 即可接入（Claude Code、Codex、CodeBuddy 等）。Docker 自架，MIT。
- **向量索引**
    - **[turbovec](https://github.com/RyanCodrai/turbovec)** — Rust／Python 的程式內向量索引，實作 Google TurboQuant：每維 2 或 4 bit（比 float32 小 7.8／15.5 倍），直接在壓縮資料上 SIMD 搜尋，作者測試比 FAISS FastScan 快 2–5 倍；不需訓練、微秒級增刪，可取代 LangChain／LlamaIndex／Haystack／Agno 的 in-memory store。MIT。⚠️ 暴力掃描、量化有損，不是資料庫服務。

## 👁️ 電腦視覺

- **視覺函式庫**
    - **[Kornia](https://github.com/kornia/kornia)** — 建立在 PyTorch 上的可微分電腦視覺函式庫：1,200+ 運算子（濾波、相機模型、對極幾何、PnP、RANSAC、LoFTR／LightGlue 特徵匹配、資料增強），整批在 GPU 上執行、大多可反向傳播；可 `torch.compile` 與匯出 ONNX。官網定位「機器人與空間 AI 的電腦視覺」。v0.9.0（2026-10）。Apache-2.0。⚠️ 只有整批 GPU 運算才比 OpenCV 快；半精度支援不完整。
- **串流 3D 重建**
    - **[LingBot-Map](https://github.com/Robbyant/lingbot-map)**（Robbyant／螞蟻集團）— 前饋式串流 3D 重建模型（ECCV 2026）：逐幀輸入影片，直接輸出相機位姿與深度、累積成點雲與軌跡，不需逐場景最佳化；錨點＋位姿參考視窗＋軌跡記憶，paged KV cache，518×378 約 20 FPS、10,000+ 幀。權重在 [Hugging Face](https://huggingface.co/robbyant/lingbot-map)，[專案頁](https://technology.robbyant.com/lingbot-map)。Apache-2.0。⚠️ 需 NVIDIA GPU；超過約 320 幀要用 keyframe／視窗模式；2.0 版改為 CC BY-NC 4.0。
- **Agentic 幾何感知**
    - **[Agentic Geometric Perception](https://arxiv.org/abs/2612.06322)**（NVIDIA 等，arXiv 2612.06322；[專案頁](https://agentic-geometric-perception.github.io)）— 讓 coding agent（Claude Code、Codex 等）針對每筆輸入寫程式，組合 VGGT、MoGe、CoTracker、SAM 3、COLMAP 等現有方法；12 種幾何感知任務的 16 個設定中，作者報告 15 個勝過現有最強方法（最多 5.8 倍）。⚠️ 只有論文、尚未釋出程式碼；每個樣本要幾分鐘到幾十分鐘。

## 📄 論文（Paper）

- **機器人與具身智慧**
    - **[MimicNow](https://arxiv.org/abs/2612.39768)**（UC Berkeley＋University of Chicago，arXiv 2612.39768；[專案頁](https://mimicnow.github.io)、[demo](https://mimicnow.github.io/demo/)、[程式碼](https://github.com/wangyenjen/MimicNow)）— 人形機器人全身動作追蹤：一張 RTX 5090 訓練 15 分鐘，單一策略在模擬中追蹤 129,514 段 BONES-SEED 動作零失敗，並零樣本部署到實體 Unitree G1；用世界模型篩檢失敗動作，並以碰撞幾何屏障避開模型不可靠的區域。程式碼 Apache-2.0，附 checkpoint。⚠️ 成績為作者自報；15 分鐘不含資料準備與編譯快取；訓練資料限非商業學術或年營收低於 100 萬美元的公司；沒有實機部署程式。
    - **[Think Slow, Act Fast](https://arxiv.org/abs/2612.32909)**（臺灣大學，arXiv 2612.32909；[專案頁](https://think-slow-act-fast.github.io)）— 讓推理很慢的前沿 agent 教機械手臂做動態任務：agent 思考時暫停 MuJoCo 模擬，示範完再擴增並蒸餾成即時策略。每個任務 20 段 agent 示範、不需人類示範，真機接滾球 75%、投進移動籃子 65%、接彈跳球 45%（agent 直接控制全為 0%）。⚠️ 程式碼尚未釋出；成績為作者自報，每項只有 20 次試驗；每個任務要各自重建場景與訓練。

---

## 📝 這次整理改了什麼

- 合併重複的分類（Robotic / Robotics）與重複項目（Hyperframe 出現兩次）。
- CrewAI、Pipecat 從 Video 移到 Agent 框架。
- 把以 Jev 為核心的工具集中成一區，方便一起比較。
- 修正 quackd 的描述（Microduck，而非 LeRobot）；TheLongSilence 標明收錄的是裡面的 Blender 硬表面 skill。
- 移除 Hyper3D 連結裡的廣告追蹤參數。
- 補上 Qwen-Image-2.1、onetake 的授權提醒。
- 「待確認」區的 OpenSlide 原本連到數位病理函式庫，已更正為簡報框架 [open-slide](https://github.com/open-slide/open-slide)，移回設計 / 前端。
- 資安區新增 7 項：open-kritt、Nuclei、Nuclei MCP、Pentest Swarm AI、Claude-Red、OWASP CVE Lite CLI、Foundry Security Spec，以及 yao-meta-skill 的 security 政策。
- 影片製作新增 6 項：Remotion、Cinetic、ChatCut、Palmier Pro、Higgsfield MCP、hook-lab；設計 / 前端新增 GSAP Skills、Hairline。
- 影片製作新增 2 項：OpenDirector、AutoMV。
- 影片製作新增 Code Video Model；推論與訓練引擎新增 Janas。
- 影片製作新增 ViMax、PenShot；模型新增「影片生成」小類（Index-AniSora）；資安的 LLM 測試區新增 DeepEval。
- Agent 框架的 Coding agent 與外掛區新增 pstack。
- 模型的影像生成區新增 FLUX 3 Image Klein。
- 依 @davepoon128 的 Threads 貼文新增 14 項 3D 工作流工具：3D 建模與生成新增 MCP for Blender、Kit USD Agents、TRELLIS.2、Hunyuan3D 2.1、Stable Fast 3D、Meshy MCP Server、HY-World 2.0、SuperSplat，並把「AI 生成 3D / 世界」拆成「AI 生成 3D 資產」與「AI 生成 3D 世界」，「3D 重建」改為「3D 重建與高斯點雲」，新增「OpenUSD / Omniverse × Agent」小類；設計 / 前端新增「網頁 3D」（three.js、threejs-skills）；新增「🎮 遊戲引擎 × Agent」分類（Unity MCP、Godot AI、Unreal Engine MCP、PlayCanvas Editor MCP）。
- 分類總檢查：Anatomy 從 3D 建模與生成移到設計 / 前端的「網頁 3D」（移除「作品範例」小類）；yao-meta-skill（改收整個專案）與 DeepEval 從資安移到 Agent 框架與編排；Agent 框架拆成「Coding agent」「Coding agent 外掛與 skill 組」「知識庫 / 文件問答」（取代「本地應用」，notebooklm-py 移入）「LLM 評測」；影片製作的「程式化動畫 / HTML → 影片」改名「程式化影片（程式碼 → 影片）」，Higgsfield MCP 與 Code Video Model 合併為「AI 影片生成」；設計 / 前端、Jev 決策模型生態、學習資源補上小類；Mellum2 移到通用 / 推理模型；機器人的「研究 / 模型」改名「研究」；更新 AI video drama platform、3DGS for model city、REA、Unsloth、Learn Docker and K8s 的說明，補上 World Labs 連結。
- 推論與訓練引擎新增 Strata Easy TW。
- 影片製作的 AI 影片生成區新增 WanGP。
- 學習資源的課程 / 教材區新增 EECS 498 AASE。
- 模型新增「資安模型」小類與 OrcaCyber Nano 1.0。
- Agent 框架與編排的知識庫 / 文件問答區新增 RAG-Anything。
- 影片製作的程式化影片區新增 Manim。
- 音訊新增 earshot。
- 機器人與具身智慧新增「基準測試」小類與 LIBERO。
- 影片製作的 AI 影片生成區新增 BeatDesign。
- 學習資源的課程 / 教材區新增 50 ML Projects to Understand LLMs。
- 推論與訓練引擎新增 DeepInfer。
- 推論與訓練引擎新增 Project Maya。
- 推論與訓練引擎新增 TurboFieldfare。
- 影片製作的 Agent 影片製作系統區新增 Jellyfish。
- 模型新增「OCR／文件解析」小類（Indra OCR）。
- 推論與訓練引擎新增 QwenGyre（論文）。
- Agent 框架與編排新增「Agent 記憶」小類（Cognee）。
- 學習資源的課程 / 教材區新增 Train LLM From Scratch。
- 影片製作的程式化影片區新增 Awesome Opus 5.5 Videos。
- 模型的影片生成區新增 Matrix-Game。
- 模型的影片生成區新增 StreamRender-H3。
- 機器人與具身智慧新增「開源硬體平台」小類與 RP1。
- Agent 框架與編排的 Agent 記憶區新增 TencentDB Agent Memory。
- 更新 Janas：補上 Intel NPU 支援、裝置指定選項與 2026-10-21 的新效能數字。
- 推論與訓練引擎新增 dLLM。
- 3D 建模與生成的 CAD / 參數化建模區新增 text-to-cad。
- 遊戲引擎 × Agent 新增「遊戲開發 Skill 組」小類與 awesome-gamedev-agent-skills。
- 遊戲引擎 × Agent 的桌面遊戲引擎區新增 Unreal Engine Skills for Claude Code。
- 分類調整：Agent 框架與編排的「知識庫 / 文件問答」「Agent 記憶」獨立成「🗂️ RAG、知識庫與記憶」；Claude Code Game Studios 移到遊戲引擎 × Agent 的「遊戲開發 Skill 組」；Promptfoo 從資安移到 Agent 框架與編排的「LLM 評測」；Qwen Fixed Chat Templates 從模型移到推論與訓練引擎；Index-AniSora 從模型移到影片製作的「AI 影片生成」；Matrix-Game、StreamRender-H3 從模型移到 3D 建模與生成，「AI 生成 3D 世界」改名「世界模型」；影片製作與設計 / 前端新增「作品與案例」小類（PDoomVideo、Awesome Opus 5.5 Videos、Anatomy）。
- Agent 框架的 Coding agent 外掛與 skill 組區新增 desloppify。
- 推論與訓練引擎新增 edge0。
- 更新 awesome-gamedev-agent-skills：77 個 skill、新增 Ebitengine 與 Defold，星數與版本基準更新至 2026-11-06。
- 學習資源的課程 / 教材區新增 The Ultimate MoE Training Handbook。
- 機器人與具身智慧的基準測試區新增 SO-101 Bench。
- 新增「👁️ 電腦視覺」分類（15-電腦視覺），收錄 Kornia。
- Agent 框架的 Coding agent 外掛與 skill 組區新增 Matt Pocock Skills。
- Agent 框架的 Coding agent 外掛與 skill 組區新增 Superpowers、ECC。
- 資安的程式碼漏洞研究區新增 Cloudflare Security Audit Skill。
- Agent 框架的 Coding agent 外掛與 skill 組區新增 claude-work-mode。
- 推論與訓練引擎新增 colibri。
- 3D 建模與生成的 AI 生成 3D 資產區新增 Idol。
- 模型的影像生成區新增 MiniMax-H3-Image。
- 設計 / 前端新增「網頁平台最佳實務」小類與 Modern Web Guidance。
- 影片製作新增「角色參考素材」小類與 AIモデル顔データベース。
- 影片製作的 AI 影片生成區新增 LibTV Skills。
- Agent 框架與編排的框架區新增 Swamp。
- 推論與訓練引擎新增 Betelgeuse。
- Agent 框架與編排的應用工作流新增 PaperOrchestra。
- 資安的滲透測試區新增 Claude-BugHunter。
- 資安的滲透測試區新增 CyberStrikeAI、PentestCode。
- 模型的程式碼模型區新增 DaisyRose-27B。
- 音訊新增 VoiceStudio。
- 3D 建模與生成新增 AnyMachine（Blender × Agent）、MeshAnything（AI 生成 3D 資產）。
- 3D 建模與生成的 3D 重建與高斯點雲區新增 3D Model Anything。
- 學習資源的課程 / 教材區新增 AI Agents for Beginners。
- 音訊新增 ACE-Step 1.5（本機音樂生成）。
- 資安的滲透測試區新增 Cairn。
- 音訊新增 dettato（多樂器音訊轉 MIDI）。
- Agent 框架與編排的應用工作流新增 last30days（近 30 天社群動態研究 skill）。
- 推論與訓練引擎新增 LlamaFactory（網頁介面零程式碼微調 100+ 種模型）。
- 影片製作的 AI 影片生成區新增 FreeVideo（8 GB 顯卡本機跑 MiniMax H3）。
- Agent 框架與編排的應用工作流新增 Fabric（prompt 模板庫與命令列工具，可一行摘要 YouTube 影片）。
- 學習資源的課程 / 教材區新增 Hands-On Large Language Models（O'Reilly 圖解 LLM 書的 Colab notebook）。
- 模型的本地可跑通用 / 推理模型區新增 Inkling 2 Mini（Thinking Machines 的迴圈 MoE 模型，32 GB Mac 可跑）。
- 資安的程式碼漏洞研究 / 弱點掃描區新增 SecurityContext。
- 資安新增威脅偵測 / 監控區，收錄 Hugging Face Nightwatch（Hub Enterprise 的 agent 異常活動監控）。
- 影片製作新增「虛擬主播 / 2D 虛擬形象」小類與 Keshin2D（瀏覽器 2D avatar，可從一張角色圖做模型）。
- 電腦視覺新增「串流 3D 重建」小類與 LingBot-Map（Robbyant 的影片轉相機軌跡＋點雲模型）。
- 資安新增「模型檔供應鏈掃描」小類與 GGUF Radar（檢查 GGUF 藏匿程式與被下毒的 chat template）。
- 學習資源的學習工具區新增 LearnHarness（AI agent 家教桌面 app，附跨 session 知識圖譜）。
- 影片製作的程式化影片區新增 Moodreel（量測參考片風格與節奏，再用程式碼畫新片）。
- 學習資源的課程 / 教材區新增 MIT 6.5940 EfficientML（MIT Han Lab 高效深度學習課程，搭配 llm-awq）。
- 推論與訓練引擎新增 OpenVINO（Intel 官方推論工具組，CPU／Intel GPU／NPU；已做靜態安全檢查）。
- 3D 建模與生成的 3D 重建與高斯點雲區新增 SHARP（Apple 單張照片 → 場景 3DGS，權重僅限非商業研究）。
- 3D 建模與生成的 AI 生成 3D 資產區新增 AssetFurnace（原 Image to 3D Lab，本機文字／圖片 → 綁骨會動的遊戲角色，App 為 Apache-2.0）。
- 影片製作的作品與案例區新增 agent-demos（同一 prompt 不同模型／coding agent 的程式化影片、3D 與遊戲產出對照）。
- 3D 建模與生成的 Blender × Agent 區新增 Scenario for Blender（Scenario 官方 Blender 擴充，視窗內雲端生成圖片／影片／3D／PBR／HDRI，附本機 MCP）。
- 3D 建模與生成的 AI 生成 3D 資產區新增 img2threejs（coding agent skill，一張參考圖 → 純程式碼、可動畫的 Three.js 模型）。
- 學習資源的課程 / 教材區新增 Hugging Face Diffusion Models Course（官方擴散模型與 Stable Diffusion 入門課，內容停在 2022–2023）。
- 電腦視覺新增「Agentic 幾何感知」小類與 Agentic Geometric Perception（NVIDIA 等，coding agent 逐樣本寫程式做幾何感知，目前只有論文）；更新 SpatialClaw：NeurIPS 2026 已接受、11 個骨幹的擴充結果與 Nemotron 3.5 合作。
- 模型的影像生成區新增 Ming-Image-0.2-Design-Layer（圖層拆解）。
- 推論與訓練引擎新增 Magnitude（Apache-2.0 本地推論引擎，MoE 分層放 GPU／RAM／SSD，附桌面 App、一鍵接 coding agent）。
- 3D 建模與生成的 AI 生成 3D 資產區新增 Charakuru（一張角色圖 → VRM 1.0 虛擬形象，agent 照 Skills 用 Tripo 與 Blender 逐步製作，source-available）。
- RAG、知識庫與記憶新增「向量索引」小類與 turbovec（TurboQuant 量化的程式內向量索引，2／4-bit，MIT）。
- 學習資源的課程 / 教材區新增 Hugging Face Training Agents Course（官方 agent 後訓練課：SFT、蒸餾、GRPO，目前只上線 Unit 0–2）。
- 更新 DSPy：3.5.0 版的變動（LiteLLM 改選用、預設 XMLAdapter、ReAct 換新實作、移除 CodeAct／ProgramOfThought）與最新數據，補上 iThome 鐵人賽中文介紹文及其過時之處。
- 資安的逆向工程區新增 Zword（Rust 寫的 agent 專用反編譯器，附 MCP server，Apache-2.0）。
- 資安的滲透測試區新增 Shannon（Keygraph 的白箱網頁應用／API 自主滲透測試，只報已實證漏洞，AGPL-3.0）。
- 學習資源的課程 / 教材區新增 RLCode Reinforcement Learning（一個演算法一個檔案的 PyTorch 強化學習範例，從 Q-Learning 到 PPO 與 Go-Explore，MIT）。
- 影片製作的虛擬主播 / 2D 虛擬形象區新增 Live2D Forge（一張立繪自動做成 WebGPU 2D avatar，MIT）。
- 資安的滲透測試區新增 Decepticon（Bitter Security 的多 agent 自主紅隊 agent，完整 kill chain 含 C2，Apache-2.0）。
- 模型的本地可跑通用 / 推理模型區新增 Muse Glimmer 1.5（Meta 的 30B 稠密多模態模型，24 GB 顯卡可跑，Apache-2.0）。
- 3D 建模與生成的 3D 重建與高斯點雲區新增 Difix3D+（NVIDIA 用單步擴散模型修復 NeRF／3DGS 瑕疵，限非商業；後繼版為 Fixer）。
- 資安的「AI agent 提示注入攻防評測」改名「LLM 紅隊與提示注入評測」，新增 garak（NVIDIA 的 LLM 弱點掃描器，Apache-2.0）。
- 資安的滲透測試區新增 OpenHack（本機原始碼掃描＋網頁應用滲透測試，發現附實跑過的 PoC，AGPL-3.0）。
- 新增「📄 論文（Paper）」分類（16-論文），收錄 MimicNow（15 分鐘訓練的人形機器人動作追蹤）。
- 論文新增 Think Slow, Act Fast（暫停模擬讓前沿 agent 示範，再蒸餾成即時的動態操作策略；程式碼未釋出）。
- 資安的程式碼漏洞研究 / 弱點掃描區新增 XSStrike（網頁 XSS 專用掃描器，非 AI 工具，GPL-3.0）。
- 資安的威脅偵測 / 監控區新增 Trapman（拖住 AI 攻擊 agent 的蜜罐迷宮，Apache-2.0）。
