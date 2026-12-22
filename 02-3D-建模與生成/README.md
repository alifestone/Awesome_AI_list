# 🧊 3D 建模與生成

讓 AI 做 3D 的工具：透過 MCP 操作 CAD／Blender／Omniverse 等專業軟體、用文字直接生成工程幾何、AI 從圖片或文字生成 3D 資產與可走動的世界、可即時操控的互動世界模型，以及從影片或 iPhone 掃描重建 3D 環境、編輯高斯點雲。

> 開放權重的 3D 生成模型（TRELLIS.2、Hunyuan3D 2.1、Stable Fast 3D、Idol、MeshAnything、HY-World 2.0、Matrix-Game、StreamRender-H3）依用途收在這裡，不放 [🧩 模型](../10-模型/)。

## CAD / 參數化建模

### [FreeCAD MCP](FreeCAD-MCP.md)

FreeCAD 的 MCP 伺服器，讓 Claude Desktop 等 MCP 用戶端直接操作開源參數化 CAD 軟體 FreeCAD。MIT。

可以做到：
- 用自然語言建立、編輯機械零件和治具等參數化模型，並截圖回饋給 AI 檢查。
- 讓 AI 依 2D 圖面重建 3D 模型。
- 自動跑 FEM 結構分析（建幾何 → 材料 → 網格 → 拘束 → 求解）。
- 當 LangChain、Google ADK 等 agent 框架的 CAD 工具。

### [Rhino MCP](Rhino-MCP.md)

把 Rhino 3D 接到 Claude、Cursor、Codex 等 AI 助理的第三方 MCP 整合（非 McNeel 官方）。MIT。

可以做到：
- 建築、產品設計師用對話快速建立或修改 Rhino 模型。
- 讓 AI 代為建構和調整 Grasshopper 參數化定義。
- 依視窗截圖反覆修正模型。

### [MAC – Multi-Agent CAD](MAC-–-Multi-Agent-CAD.md)

清華大學 IEI Lab 的 text-to-CAD 框架：四個 agent 分工，把自然語言需求轉成可編輯的 build123d 程式碼與 B-rep 模型，而不只是渲染圖。MIT。

可以做到：
- 從一句描述產出可 3D 列印的零件，匯出 STEP／STL。
- 把機構拆成多個零件分別生成，再組裝、驗證並匯出（可產生 URDF 給模擬器）。
- token 用量約為單一 agent 做法的 1/116。

### [text-to-cad](text-to-cad.md)

給 Claude Code、Codex、Cursor、Gemini、Grok 等 agent 的 CAD 外掛與 12 個 skill：在本機用 build123d 寫程式產生模型，輸出 STEP／STL／3MF／GLB，並在對話或瀏覽器裡的 CAD Viewer 檢視。MIT；⚠️ 預設送出匿名用量統計（可關閉）。

可以做到：
- 用文字或參考圖建立、修改零件，從 step.parts 抓現成螺絲、軸承、馬達的 STEP 檔來組裝。
- 做鈑金／CNC／射出成型的 DFM 檢查與 3D 列印可列印性檢查，產出標註尺寸的工程圖 PDF 與 DXF。
- 寫 URDF／SRDF／SDF 給機器人模擬，或用 OrcaSlicer 切片、直接送到 Bambu Lab 印表機。

### [USD BRep](USD-BRep.md)

NVIDIA Omniverse 開源的 NURBS BRep 實體建模函式庫（C++／Python），可原生匯入匯出 OpenUSD。Apache-2.0。

可以做到：
- 用 Python 做布林運算、掃掠、倒角、偏移、網格化等實體建模（`pip install usd-brep`）。
- 在 OpenUSD／Omniverse 管線中保存與交換精確的 CAD 實體，而不只是網格。
- 修復與驗證其他工具輸出的 USD BRep 資產。
- 用 repo 附的 `text-to-3d-asset-generation` agent skill，讓 agent 依文字描述做出 CAD/USD 資產。

## Blender × Agent

### [MCP for Blender](MCP-for-Blender.md)

最廣為使用的社群 Blender MCP（原名 blender-mcp）：讓 Claude、Codex、Cursor 等 AI 在開著的 Blender 裡寫 Python、建模、上材質、匯入素材並截圖自我檢查。MIT；AI 生成模型可自備金鑰或訂閱 Premium。

可以做到：
- 用對話搭建場景、擺道具、打光、設定攝影機，AI 從多角度截圖檢查成果。
- 搜尋並匯入 Poly Haven、Sketchfab、Poly Pizza 素材，或用 Hunyuan3D／Tripo／Rodin 生成模型。
- 當 cc-blender-skill 等 Blender skill 包的底層 MCP 後端。

### [cc-blender-skill](cc-blender-skill.md)

Claude Code 的 Blender skill 組：把「做一把劍並用三點打光渲染」這類需求轉成 Blender Python，經 Blender MCP 執行。MIT。

可以做到：
- 用自然語言建模、上材質、打光、運鏡、渲染與做動畫。
- 依參考圖、三視圖、貼圖包做較精確的重建。
- 匯出 glTF／FBX 給遊戲引擎（含 Unreal 碰撞網格）。

### [TheLongSilence](TheLongSilence.md)

Claude Opus 5 做的瀏覽器太空探索遊戲。收錄重點是 repo 裡的 `blender-hardsurface` skill：作者把建一艘 162 公尺勘測艇學到的技巧整理成 Claude skill。MIT。

可以做到：
- 讓 Claude 透過 Blender MCP 做太空船、太空站等科幻硬表面模型與概念渲染。
- 查 Blender 4.x 遷移到 5.x 的 API 陷阱。
- 研究「AI 做出來的完整 WebGL 遊戲」的架構。

### [AnyMachine](AnyMachine.md)

讓 agent（作者用 Claude Code）以 Blender Python 腳本做出真的會動的機械與道具：從生成網格量出關節軸、重建乾淨的可動部件，每個關節一個 0–1 參數並烘成 glTF action，再自動檢查穿模與腳步滑移；也有「概念圖 → 參考板 → 零件清單 → 腳本」的完整流程。代表作是一支腳本生成的 30 公尺液壓步行機 Stilt。MIT；⚠️ 實驗性質，沒有 API。

可以做到：
- 把 Meshy／Tripo 生成的筆電、四足、蜘蛛變成關節正確、不穿模、能在遊戲引擎用一個參數驅動的 GLB。
- 讓 agent 照 PIPELINE.md 從一張概念圖做出綁好骨、有動畫的大型機械。
- 參考零件逐一建模、並排比對的做法，提升 agent 做複雜硬表面道具的品質。

### [Scenario for Blender](Scenario-for-Blender.md)

Scenario 官方 Blender 擴充（Blender 5.0+）：在 3D 視窗側欄用 Scenario 雲端生成圖片、影片、3D 網格、PBR 材質、音訊與 360 環境／HDRI，可拿場景截圖或選取的網格當參考；內建本機 MCP server `scenario-blender`，一鍵接 Claude Code、Codex、Cursor。GPL-3.0-or-later；⚠️ 實驗性質，需 Scenario 帳號，生成消耗點數。

可以做到：
- 生成 PBR 貼圖組並套到指定材質槽，或生成 HDRI／360 全景直接套到 World。
- 用 Blockout 把一段文字描述變成灰模場景，再用 Render Image／Video 從場景截圖出概念圖或影片。
- 讓 agent 透過本機 MCP 讀取開著的場景並生成素材放進去（執行任意 Python 預設關閉）。

## OpenUSD / Omniverse × Agent

### [Kit USD Agents](Kit-USD-Agents.md)

NVIDIA Omniverse 官方的 USD agent 基礎 repo：Chat USD 讓你在 Omniverse Kit 裡用白話編輯 USD 場景，另附 4 個 MCP 伺服器，給 AI 程式助理查 USD／Kit／OmniUI／Isaac Sim 的 API 與範例。Apache-2.0（需 NVIDIA API Key）。

可以做到：
- 在 Kit 裡用對話產生並執行 USD 程式碼、搜尋素材、分析與修改場景；Stage Builder 可分步搭建整個場景。
- 讓 Claude Code、Cursor 寫 Kit 擴充套件或 Isaac Sim 腳本時查到正確 API，減少幻覺。
- 當範本開發自家的 Omniverse／USD agent。

## AI 生成 3D 資產

### [Hyper3D（Rodin）](Hyper3D（Rodin）.md)

Deemos 的 AI 3D 模型生成平台，主力產品 Rodin 可從文字或圖片生成 3D 資產。商業服務。

可以做到：
- 替遊戲、AR／VR、電商快速產出 3D 資產。
- 從概念圖做模型草稿，再匯入 DCC 工具細修；可匯出 STL 做 3D 列印。
- 透過 API 或 agent 工具批次生成。

### [TRELLIS.2](TRELLIS.2.md)

Microsoft 的 4B 參數圖片生成 3D 模型，以 O-Voxel 稀疏體素產出含完整 PBR 材質的 GLB 資產，H100 上 512³ 約 3 秒。程式碼與權重為 MIT 授權（⚠️ 相依的 nvdiffrast／nvdiffrec 限非商業使用）。

可以做到：
- 單張圖片生成帶 Base Color、Roughness、Metallic、Opacity 的 3D 資產，匯出 GLB。
- 處理開放曲面、非流形、內部封閉結構等複雜拓撲。
- 為既有 3D 形狀生成 PBR 貼圖。
- 用完整訓練程式碼在自有資料集上微調。

### [Hunyuan3D 2.1](Hunyuan3D-2.1.md)

騰訊混元的圖片生成 3D 系統，Shape（3.3B）生成幾何、Paint（2B）生成 PBR 貼圖，並開源權重與訓練程式碼。⚠️ 採騰訊混元 3D 2.1 社群授權：不適用歐盟、英國、南韓，月活躍使用者超過 100 萬須另行申請。

可以做到：
- 單張圖片生成幾何，再自動上 PBR 材質貼圖。
- 為既有白模生成 PBR 貼圖。
- Gradio 介面（含低顯存模式）、FastAPI 伺服器、ComfyUI 與 Unity 社群整合。
- 用官方訓練程式碼微調。

### [Stable Fast 3D](Stable-Fast-3D.md)

Stability AI 以 TripoSR 為基礎的單圖快速 3D 重建模型，約 0.5 秒產出已展 UV、去光照、含材質參數的貼圖網格，約 6GB 顯存即可執行。⚠️ Stability AI Community License：年營收超過 100 萬美元須購買企業授權。

可以做到：
- 單張照片快速生成已展 UV 的貼圖 GLB 網格。
- 預測粗糙度、金屬度與法線貼圖，並去除照片光照。
- 三角形或四邊形重新網格化，可指定目標頂點數。
- ComfyUI 節點；可在 CUDA、Mac MPS（實驗性）、CPU 上執行。

### [Idol](Idol.md)

Speridlabs 的單圖生成 3D 高斯點雲模型：一張渲染圖、生成圖或照片自動去背後，生成最多 1,048,576 個高斯並補出背面，輸出標準 3DGS `.ply`，峰值約 7.2 GB 顯存。Apache-2.0（⚠️ 依賴的 DINOv3、FLUX.2 VAE 各有授權且需申請存取，FLUX.2-dev 標示為非商業授權）。

可以做到：
- 單張圖片生成可旋轉檢視的 3DGS 物件，照片與渲染圖有各自的前處理模式。
- 用 Python API 或命令列批次生成，指定高斯數量（32,768～1,048,576）與隨機種子。
- 輸出可直接交給 SuperSplat 清理、壓縮與發布。

### [Meshy MCP Server](Meshy-MCP-Server.md)

Meshy 官方 MCP 伺服器，提供 28 個工具，讓 Claude Code、Cursor 等 agent 直接呼叫 Meshy 雲端 3D 生成。伺服器為 MIT 授權，但需要 Pro 以上方案的 API 金鑰並消耗付費點數。

可以做到：
- 文字／圖片／多圖生成 3D，Smart Topology 生成指定面數的乾淨網格。
- 重新網格化、重新貼圖（最高 8K）、UV 展開、格式轉換。
- 人形角色自動綁骨、套動畫、文字生成動作。
- 3D 列印：可列印性檢查與修復、多色 3MF、自動拆件、送切片軟體。

### [MeshAnything](MeshAnything.md)

ICLR 2025 論文的官方實作（V2 為 ICCV 2025）：用自迴歸 Transformer 把掃描、重建或其他模型生成的稠密網格／點雲，轉成像美術手做的低面數、布線乾淨的網格，相當於 AI 自動重新拓撲。V1 最多 800 面、V2 1,600 面，A6000 上約 7 GB 顯存、30 秒。⚠️ S-Lab 授權，僅限非商業。

可以做到：
- 把 Marching Cubes 產生的雜亂網格轉成低面數網格，方便美術修改或做動畫。
- 串在 Rodin 等生成器後面，從文字／圖片一路得到低面數模型。
- 研究網格 token 化與自迴歸網格生成（V2 附訓練程式碼）。

### [AssetFurnace](AssetFurnace.md)

本機跑的開源 3D 資產工作室（原名 Image to 3D Lab）：一句話、一張圖或現成模型進去，自動生成參考圖、3D 模型、減面清理、綁骨並套動作，輸出可進 Godot／Unity／Unreal／Blender 的 GLB。後端可選 Pixal3D、TRELLIS.2、Hunyuan3D、Stable Fast 3D，特別支援 Apple Silicon，也能跑 NVIDIA 與 AMD（ROCm）。App 為 Apache-2.0（⚠️ 各後端模型授權不同，例如 Hunyuan3D 排除歐盟／英國／南韓）；另有付費雲端版。

可以做到：
- 從一句話做出綁好骨、帶 21 種動作預設的人形角色，可匯出 Unity Humanoid 骨骼或 Roblox 模型。
- Pixel Match 把原圖像素投影回減面後的模型，文字與臉保持清楚；一張道具圖拆成九個帶 LOD 的道具。
- 附 MCP server，讓 Claude Code、Codex 等 agent 生成、檢查、調整資產。

### [img2threejs](img2threejs.md)

給 Claude Code、Codex、OpenCode、Hermes 用的 skill：一張參考圖進去，agent 不抽網格、不下載素材，而是寫出一個 TypeScript 的 `THREE.Group` 工廠函式，用基本幾何與程序化 shader 把物件或角色「用程式碼重建」，附 pivot／socket／collider，可直接做動畫。分階段生成、每個 pass 渲染比對，Python 腳本把關、省 token。Apache-2.0。

可以做到：
- 從一張道具或角色圖做出輕量、零件可動的 Three.js 模型，放進網頁或瀏覽器遊戲。
- 先列細節清單（倒角、螺絲、刻線、磨損）再生成，並回報看不到的區域是推測的。
- 透過外掛延伸到角色綁骨動畫（character）、CS2 武器造型（cs2），或轉出 GLB 網格（img2glb）。

### [Charakuru（きゃらくる）](Charakuru.md)

一張角色全身圖 → VRM 1.0 虛擬形象的工具包：本機瀏覽器 App ＋ 給 Claude Code／Codex 的製作 Skills。分七步（多視角圖、Tripo 生成網格、拆件 UV 貼圖組裝、綁骨與擺動物、表情、試駕），每步停下讓你在 App 檢查再繼續，Blender 全由 agent 操作。成品約 10 萬面四邊面網格。需 Tripo 點數；⚠️ 自訂 source-available 授權（非開源，模型可商用販售，大公司需另簽）。

可以做到：
- 把原創角色插圖做成帶骨架、頭髮裙子擺動、表情與嘴型的 VRM，用在直播或 VRM 應用。
- 單張圖要求重畫、只重做頭或身體網格，完成後再要求改顏色、擺動物或加表情。
- 布線乾淨的四邊面網格，方便之後在 Blender 裡手動修改。

## 世界模型

### [World Labs](World-Labs.md)

李飛飛等人創辦的「空間智慧」公司，產品 Marble 能從文字、圖片、影片或粗略 3D 配置生成可探索的 3D 世界。商業服務。

可以做到：
- 從概念圖或實景照片／影片，生成可以走動的 3D 場景。
- 匯出高斯點雲、網格或影片，給遊戲引擎、Blender、Maya 等使用。
- 產生機器人模擬用的環境（可匯出碰撞網格）。

### [HY-World 2.0](HY-World-2.0.md)

騰訊混元的 3D 世界模型：從文字或一張圖生成可走動、可匯入遊戲引擎的 3D 世界（3DGS／網格），也能從照片或影片重建 3D。⚠️ 騰訊社群授權，不適用歐盟、英國、南韓。

可以做到：
- 從一句描述或概念圖生成可自由探索的 3D 場景，匯入 Blender／Unity／UE／Isaac Sim。
- 用 WorldMirror 2.0 從多張照片或影片一次推論出點雲、深度、相機與 3DGS。
- 線上產品可用第一人稱或第三人稱角色在生成的世界裡走動（含碰撞）。

### [Matrix-Game](Matrix-Game.md)

Skywork AI 的開源互動世界模型系列。3.0（以 Wan2.2-TI2V-5B 為基底）給一張圖和一段文字，就依鍵盤滑鼠動作即時生成第一人稱畫面，加了長時記憶讓場景前後一致，官方稱 720p 40 FPS。4.0 改成遊戲引擎負責玩法與物理、模型只把低多邊形畫面渲染成精緻畫面，附三個可玩場景。3.0／4.0 為 Apache-2.0（1.0／2.0 為 MIT）。⚠️ 3.0 只在 A／H 系列 GPU 測過；4.0 最低支援 RTX 5070 Ti。

可以做到：
- 從一張圖生成可用動作操控、一分鐘以上仍保持一致的探索影片。
- 在消費級顯卡上試玩 AI 神經渲染的射擊與賽車遊戲，或讓 coding agent 改遊戲規則。
- 研究動作條件影片生成與世界模型（類似 Genie 的開源路線）。

### [StreamRender-H3](StreamRender-H3.md)

NVIDIA Research 的互動世界研究：three.js 寫的賽車遊戲負責地圖、物理與輸入，每幀只輸出語意分割圖，再由以 MiniMax-H3 微調、蒸餾成 2 步的串流影片模型即時畫成寫實畫面；換一張參考圖就能換天氣、時段與風格。程式碼與權重都已公開。⚠️ 需要同一 NVLink 域內 8 張資料中心級 GPU（官方用 GB200）與約 273 GB 磁碟；權重為 MiniMax-H3 社群授權，排除歐盟、英國、南韓與美國；目前只訓練了賽車場景。

可以做到：
- 研究遊戲引擎＋生成式渲染、串流擴散與少步蒸餾的完整做法。
- 參考用語意圖當引擎與影片模型之間的介面，讓別的引擎接上渲染器。
- 在 8 卡 NVLink 叢集（如 GB200／NVL72）上跑可用 WASD 駕駛的即時寫實賽車 demo。

## 3D 重建與高斯點雲

### [3D Gaussian Splatting for model city](3D-Gaussian-Splatting-for-model-city.md)

一條端到端管線：拿手機繞拍一段影片，自動抽幀、去模糊、用 COLMAP 求相機位姿、用 Nerfstudio 訓練 3DGS，輸出 PLY／USDZ，再生成碰撞網格放進 Isaac Sim。⚠️ 未附授權檔。

可以做到：
- 快速替機器人模擬建立寫實的實景數位分身。
- 在 Isaac Sim 裡做出「寫實外觀 + 物理碰撞」兼具的場景。
- 當學習 3DGS 完整流程的範例專案。

### [SuperSplat](SuperSplat.md)

PlayCanvas 的網頁版 3D 高斯點雲編輯器：在瀏覽器裡檢視、清理、壓縮、做攝影機動畫，再一鍵發布到 superspl.at。本身不做 AI 生成，負責點雲產出後的處理。MIT。

可以做到：
- 清除 3DGS 的漂浮點、裁切範圍、對齊合併多個掃描。
- 在 PLY／SOG／SPZ／splat 等格式間轉換與壓縮，或匯出單一 HTML 檢視器自架。
- 發布成可分享、可嵌入的 3D 場景頁，加註解、視角與攝影機飛越動畫。

### [3D Model Anything](3D-Model-Anything.md)

Wes Bos 的開源專案：iPhone app 用 LiDAR 掃房間（RoomPlan 牆門窗、LiDAR 網格、帶位姿的照片、深度），再用附的 scan-to-threejs skill 讓 agent 以掃描為量測、照片為參考，建出可編輯的 Three.js 場景，並用同機位渲染和原照片比對、反覆修正。附 Three.js 檢視器與辦公室示範。程式碼與 skill 為 MIT。⚠️ 需 LiDAR iPhone 並自行用 Xcode 建置，App Store 尚未上架；不是一鍵轉換。

可以做到：
- 把自己的房間、辦公室做成可在網頁上走動、可編輯的 Three.js 場景。
- 用「同機位渲染 vs. 原照片」的迴圈讓 agent 自己找出並修正建模誤差。
- 取得帶相機位姿、深度與 LiDAR 網格的室內掃描資料。

### [SHARP](SHARP.md)

Apple 的單目新視角合成模型（ICLR 2026）：一張照片一次前饋、一般 GPU 不到一秒就推論出整個場景的 3D 高斯點雲，有公制尺度，輸出標準 3DGS `.ply`，可在原機位附近以超過 100 FPS 渲染新視角。預測可跑 CPU／CUDA／Mac MPS，渲染軌跡影片限 CUDA。程式碼為寬鬆授權。⚠️ 權重僅限非商業研究。

可以做到：
- 把一張照片變成可以小幅推拉、平移鏡頭的 3D 場景（視差動畫、「3D 照片」）。
- 用 `sharp predict --render` 從單張關鍵幀輸出相機軌跡影片。
- 輸出的 `.ply` 直接丟進 SuperSplat 檢視、清理與發布。

### [Difix3D+](Difix3D+.md)

NVIDIA 的 3D 重建修復工具（CVPR 2025 Oral）：用單步擴散模型清掉 NeRF／3DGS 在新視角的漂浮物、破洞與模糊，可在訓練途中把修好的畫面蒸餾回 3D，也可在渲染後逐張修。附 nerfstudio 與 gsplat 範例。⚠️ 限非商業；官方已視為上一代，建議改用更快、可商用的後繼版 [Fixer](https://github.com/nv-tlabs/Fixer)。

可以做到：
- 改善拍攝不足、鏡頭一偏離就破圖的 3DGS／NeRF 場景。
- 附一張乾淨的參考照片，引導修復單張渲染圖。
- 用自己的「瑕疵圖／乾淨圖」配對資料微調。

## 怎麼挑

- 要**精確、可製造的工程模型**：FreeCAD MCP、Rhino MCP、MAC，或在 OpenUSD 管線裡用 USD BRep；想讓自己的 agent 一路做到製造檢查、工程圖與送印，用 text-to-cad。
- 要**讓 AI 操作 Blender**：MCP for Blender 是底層連線，再搭 cc-blender-skill 或 TheLongSilence 的 skill 提升品質；要做**會動、綁好骨的機械或道具**，參考 AnyMachine 的腳本與流程；要**在 Blender 裡直接生成貼圖、PBR 材質、HDRI、灰模與渲染圖**（雲端付費），用 Scenario for Blender。
- 要**在 Omniverse／Isaac Sim 裡用 agent**：Kit USD Agents。
- 要**從圖片生成單一 3D 資產**：想本機跑、可商用選 TRELLIS.2（注意相依套件授權）或 Stable Fast 3D（最快、顯存需求低）；要 PBR 品質選 Hunyuan3D 2.1（注意地區限制）；要**本機一條龍做到綁骨、會動的遊戲角色**（含 Mac），用 AssetFurnace；要**把角色插圖做成綁骨、擺動、表情齊全的 VRM 虛擬形象**，用 Charakuru（需 Tripo 點數）；要**純程式碼、零件可動的 Three.js 模型**（不是網格檔），讓 coding agent 用 img2threejs 重建；不想架 GPU、要 agent 一路做到綁骨動畫，用 Meshy MCP Server 或 Hyper3D。
- 已經有稠密網格（掃描、重建、生成），要**轉成低面數、布線乾淨的網格**：MeshAnything（非商業、面數上限 1,600），商用可改用 Meshy 的 Smart Topology 或 Stable Fast 3D 的重新網格化。
- 要**單圖直接生成 3D 高斯點雲**（不是網格）：Idol（約 8 GB 顯存；注意相依編碼器的授權），生成後可用 SuperSplat 清理與發布。
- 要**整個可探索場景**：World Labs（商業服務）或 HY-World 2.0（開源，需多張 GPU）。
- 要**可用鍵盤滑鼠即時操控的互動世界／遊戲畫面**：Matrix-Game（消費級顯卡可跑 4.0）；有 8 卡 NVLink 叢集、要研究引擎＋生成式渲染：StreamRender-H3。
- 要**從真實場景重建**：要寫實外觀（點雲）用 3DGS for model city；要把房間做成可編輯的 Three.js 幾何，用 3D Model Anything（需 LiDAR iPhone）；只有**一張照片**、想做小幅鏡頭移動的場景：SHARP（不到一秒；權重限非商業研究）；重建後要清理、壓縮、發布點雲：SuperSplat；**新視角有瑕疵、破圖**，要用 AI 修：Difix3D+（限非商業，附 nerfstudio／gsplat 範例），商用或新專案用其後繼版 Fixer。
- 要**網頁上的互動 3D**：見 [🎨 設計 / 前端](../04-設計---前端/) 的網頁 3D（three.js、Anatomy）。
- 要**做遊戲**：見 [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/)。
