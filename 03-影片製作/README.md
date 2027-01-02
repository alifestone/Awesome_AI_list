# 🎬 影片製作

讓 AI 做影片的工具：從「給主題就出片」的全自動系統、用程式碼寫動畫再渲染成影片的框架、呼叫影片模型生成畫面的工具與開源影片模型，到讓 agent 剪片、看懂影片、拆解爆紅短片的 skill、維持角色臉孔一致用的參考素材，以及 AI 做的影片作品與 prompt 範例。

## Agent 影片製作系統（從主題到成片）

### [OpenMontage](OpenMontage.md)

開源 agentic 影片製作系統，把 Claude Code、Cursor 等 coding agent 變成影片工作室：agent 負責研究、寫腳本、生素材、剪輯與合成。AGPL-3.0。

可以做到：
- 從一句描述產出解說動畫、預告片、紀錄片式蒙太奇。
- 把長篇 Podcast 或訪談切成多支社群短片，做字幕翻譯與多語配音。
- 參考爆紅影片的節奏做原創版本；可接本地 ComfyUI，不付費也能做。

### [MoneyPrinterTurbo](MoneyPrinterTurbo.md)

最熱門的開源 AI 短影音生成器之一：輸入主題，自動完成腳本、配音、素材、字幕、配樂與剪輯，每個階段都能手動調整。MIT。

可以做到：
- 大量產出知識型、資訊型短影音（TikTok、Reels、Shorts）。
- 從關鍵字快速做出含配音與字幕的草稿，再人工微調。
- 透過 API、CLI 或 WebUI 接進 n8n 等自動化流程批次生成。

### [video-autopilot-kit](video-autopilot-kit.md)（已退休）

**2026-11-19 已退休**，v0.29.0 拿掉了所有程式，只剩退休公告。原本是從實戰頻道抽出來的 YouTube／短影音自動化框架，後期改成 Editkin 的 agent 剪輯規則；作者建議改用 [Editkin](https://github.com/Hao0321/Editkin/releases/latest)（免費可商用、閉源的本機剪輯器，可讓 Claude Code、Codex 透過 MCP 剪片）。MIT。

可以做到：
- 照條目裡的步驟移除舊的 `video-autopilot` skill，把舊專案移到 Editkin。
- 翻舊版 Release 參考短影音品管閘門的設計（不再維護）。

### [AI video drama platform](AI-video-drama-platform.md)

非常早期的 AI 短劇實驗專案，流程是「故事大綱 → LLM 結構化分鏡 → ComfyUI 產圖 → FFmpeg 合成」。目前只是後端骨架。⚠️ 未附授權檔。

可以做到：
- 學習 LLM 結構化輸出串 ComfyUI、FFmpeg 的流水線寫法。
- 當自建 AI 分鏡／短劇產生器的起點；還不能直接產出可發布的成片。

### [OpenDirector](OpenDirector.md)

自架的 AI 影片工作室：輸入一句構想，9 個 LangGraph agent 依序產出研究、故事、分鏡、角色、配音與配樂，再渲染成片；另有用素材庫量產短影音的批次模式。Docker 一鍵部署。LGPL-3.0。

可以做到：
- 從一句話做出有角色、分鏡、旁白的短故事影片（以靜態分鏡圖為主）。
- 用 34 種內建美術風格統一畫面，分鏡可預覽、腳本可手改。
- 批次產出知識型短影音，資料都留在自己的伺服器。

### [AutoMV](AutoMV.md)

輸入一整首歌，自動生成長篇音樂 MV 的多 agent 研究系統：先分析段落、人聲與歌詞，再由編劇、導演、驗證 agent 協作，用角色庫維持角色一致，演唱鏡頭會對嘴。附論文與評測基準。Apache-2.0。

可以做到：
- 為獨立音樂人的歌做出有故事、有對嘴鏡頭的 MV 初稿（論文估計每首約 $10–20、30 分鐘）。
- 研究音樂轉影片、長片角色一致性的做法。
- 用 12 項基準評測自己的 MV 生成系統。

### [ViMax](ViMax.md)

港大 HKUDS 的多 agent 影片創作框架：編劇、導演、製片、影片生成一條龍，輸入可以是一句點子、一份劇本或一部小說，目標是角色與場景一致的長片。有 TUI 與 Web UI，模型全走 API。MIT。

可以做到：
- 從構想做出多場景的故事短片或兒童動畫。
- 把劇本或小說章節轉成影片初稿（Script2Video、Novel2Video）。
- 上傳照片，讓自己或寵物在故事裡客串（AutoCameo）。

### [PenShot](PenShot.md)

只做「劇本 → 分鏡」這一段的 LangGraph 多 agent 系統：把任何劇本切成鏡頭片段，替每段寫好 Sora／Veo／可靈用的中英提示詞、負面提示詞與音訊提示詞，並用記憶與向量檢索維持角色一致。不直接出影片。MIT。

可以做到：
- 把短劇、小說改編劇本批次轉成可貼進影片模型的分鏡提示詞。
- 當自建影片流水線的前段，透過 SDK、REST API 或 MCP 串接。

### [Jellyfish](Jellyfish.md)

自架的 AI 短劇製作工作台：劇本拆成鏡頭，抽出角色、場景、道具、服裝集中管理以維持一致，鏡頭確認就緒後再派發圖片與影片生成，所有任務在同一個任務中心追蹤。React＋FastAPI，Docker Compose 部署。Apache-2.0。⚠️ 內建只接 OpenAI、火山引擎、阿里百鍊；介面以簡體中文為主。

可以做到：
- 把短劇劇本拆成分鏡，逐鏡確認素材與對白後批次生成圖片與影片。
- 在多集、多鏡頭之間重複使用同一組角色、場景、服裝，減少長相與風格飄移。
- 當團隊的 AI 短劇製作後台，追蹤每個生成任務的狀態與結果。

## 程式化影片（程式碼 → 影片）

### [Remotion](Remotion.md)

用 React 元件描述畫面、再渲染成影片的框架，是程式化影片類工具中歷史最久、生態最完整的。有官方 agent skills。⚠️ 自訂授權：個人與 3 人以下公司免費，較大的公司需付費。

可以做到：
- 用 coding agent 產出知識動畫、產品介紹、社群短片。
- 依資料批次產生大量個人化影片（年度回顧、報表影片）。
- 在自家產品內嵌影片編輯或預覽；也是 Cinetic、OpenMontage 等工具的渲染引擎。

### [HyperFrames](HyperFrames.md)

HeyGen 的開源框架：寫 HTML／CSS／動畫，渲染成確定性的 MP4，專為 AI agent 設計。Apache-2.0，無商用門檻。

可以做到：
- 產品發表片、功能公告、網站導覽影片。
- PR 變更說明影片（程式碼 diff 動畫、旁白、字幕）。
- 資料視覺化、chart race、地圖動畫、文件或 PDF 轉影片。
- 在 CI 中渲染可重現的動態圖像。

### [Manim](Manim.md)

3Blue1Brown 用來做影片的 Python 數學動畫引擎（ManimGL，套件名 `manimgl`）：用程式碼描述公式、座標軸、圖形怎麼變化，再即時預覽或渲染成影片。另有更適合新手的社群版 Manim CE，兩版語法不相容。本身不是 AI 工具。MIT。

可以做到：
- 做數學、物理、演算法、機器學習的解說動畫，公式可以逐字變形。
- 讓 coding agent 依文字描述寫出可重跑、可修改的教學動畫。
- 參考 3Blue1Brown 公開的影片原始碼學寫法。

### [MoviePy](MoviePy.md)

用 Python 寫程式剪片的老牌函式庫（`pip install moviepy`）：把影片、音訊、圖片讀成 numpy 陣列，用程式做剪裁、串接、疊字幕與標題、合成與自訂特效，再輸出成 MP4／WebM／GIF。底層呼叫 FFmpeg，比直接用 ffmpeg 慢。本身不是 AI 工具。⚠️ v2.0 與 v1 不相容，網路上的舊教學與 AI 生成的程式碼常用 v1 語法。MIT。

可以做到：
- 讓 coding agent 寫腳本，批次剪輯、加字幕與標題、合成素材。
- 逐像素處理影格，寫自訂特效或程式化生成畫面。
- 把影片轉成 GIF，或做大量重複性的影片處理。

### [Cinetic](Cinetic.md)

讓 coding agent「導演」一支短片的 skill：先構思故事，再定品牌、配樂並渲染，最後用腳本與多個評審角色檢查成品。MIT。

可以做到：
- 產品發表的預告片、landing page 的無聲功能循環動畫。
- Reels／TikTok 直式短片、logo 片頭。

### [onetake](onetake.md)

做「一鏡到底」動態影片的 Claude Agent Skill：每個段落都從上一個畫面長出來，避免投影片感。⚠️ PolyForm Noncommercial（非商用）。

可以做到：
- 產品發表片、預告片、App 功能演示。
- 用截圖重建 UI 做高畫質運鏡，不必錄螢幕。
- 參考動態設計的節奏、銜接、運鏡方法論。

### [Moodreel](Moodreel.md)

「Moodboard in, reel out」：在本機量測參考影片的配色、質感、時間、緩動與運鏡，讓 coding agent 寫成有出處的風格包，再用程式碼（`window.render(t)`）畫出同風格、內容全新的影片；`compare`／`diff` 找出跟參考差最多的段落與剪接點偏差幾幀。附配樂、對拍、交付檢查，可匯出到 HyperFrames／Remotion。核心 MIT。⚠️ pre-alpha；量測準度只在程式渲染的測試片上驗證過；選用的 `kit/3dcv` 為 CC BY-NC-SA（非商用）。

可以做到：
- 學一支喜歡的動態設計片的節奏與運鏡，做成自己產品的影片。
- 把視覺風格整理成有數據根據、可重複使用的風格包。
- 重製時逐鏡比對，知道哪幾秒差最多、剪接點差幾幀。

## 剪輯 / 處理

### [ffmpeg-skill](ffmpeg-skill.md)

給 coding agent 的本機剪輯 skill：42 支 Python 腳本呼叫 ffmpeg，流程是量測 → 盡量無損剪輯 → 檢查 → 驗證。不用雲端、不用 API key，也能當 MCP。MIT。

可以做到：
- 剪片段、刪靜音、加字幕、響度標準化、調色、轉直式畫面。
- 一支影片輸出多個平台版本，並自動檢查規格。
- 處理不想上傳雲端的內部或客戶素材。

### [ChatCut](ChatCut.md)

線上對話式剪輯服務；agent-plugin 讓 coding agent 透過 MCP 直接改你 ChatCut 雲端專案的時間軸。商業服務。

可以做到：
- 依逐字稿刪贅字與停頓，快速初剪口播、訪談、教學影片。
- 自動上字幕（含繁體中文）。
- 加配樂、配音與簡單動態圖形。

### [Palmier Pro](Palmier-Pro.md)

以 Premiere Pro 為目標、為 AI 打造的 macOS 剪輯軟體，內建 AI 生成並開放 MCP server。⚠️ v0.7.6 以前為 GPLv3，之後的版本改為專有授權。

可以做到：
- 讓 Claude Code 或 Codex 直接剪本機專案，同時保留圖形化時間軸可人工微調。
- 在同一條時間軸混用實拍素材與 AI 生成片段。

### [FilmCraft](FilmCraft.md)

開源非線性剪輯軟體，用純 Rust 寫成，可在 macOS、Windows、Linux 與瀏覽器中執行。每個操作都是一個命令，UI、CLI 與 MCP server 共用同一套命令，agent 可以像人一樣剪、調色、混音與匯出。MIT 或 Apache-2.0 雙授權。

可以做到：
- 多軌時間軸剪輯、三點剪輯與各種修剪工具，並有調色、特效、混音與字幕。
- 讓 agent 透過 MCP 或 JSON 控制通道操作專案。
- 研究或參與開源 NLE 的開發。

⚠️ alpha 階段，尚不能直接開啟 `.prproj`，大型素材與部分色彩處理仍偏慢。

## AI 影片生成

### [WanGP](WanGP.md)

給「顯卡不夠好」的人用的本機生成式 AI 整合 App：一個瀏覽器介面跑 Wan、LTX、Hunyuan Video、MiniMax H3 等開源影片模型，也包含圖像、TTS／音訊與 3D 模型，部分模型 6 GB VRAM 就能跑。約 1 萬顆星。⚠️ 自訂授權 WanGP Community License：可免費使用、作品可商用，但不能轉售或做成付費服務。

可以做到：
- 用家用顯卡在本機做文生影片、圖生影片、首尾幀、角色替換、影片配音與配樂。
- 用內建的 Deepy 助理從一段 brief 規劃分鏡、生成並檢查整支短片。
- 透過 MCP server 讓 Claude Code 等 agent 呼叫本機的影片、圖像與語音模型。

### [FreeVideo](FreeVideo.md)

在自己的電腦上跑 MiniMax H3 影片模型的開源引擎：最低 8 GB VRAM＋16 GB 記憶體，依硬體自動調整權重放置與精度；以 ComfyUI 外掛形式提供，附 Windows／Mac／Linux 一鍵啟動器。程式碼 Apache-2.0。⚠️ 模型授權排除歐盟、英國、南韓、美國；Mac 版為實驗性且很慢。

可以做到：
- 用 8～16 GB 顯卡在本機做文生影片、首尾幀影片，先看半解析度預覽再出完整版。
- 在時間軸上剪輯、一段接一段生成超過一分鐘的影片。
- 讓 Claude Code、Codex 等 agent 連進來自行生成、剪輯與匯出影片。

### [Higgsfield MCP](Higgsfield-MCP.md)

AI 影像／影片生成平台 Higgsfield 的 MCP server，不需 API key 就能讓 Claude 呼叫平台上 30 多個圖像與影片模型。商業服務。

可以做到：
- 讓 Claude 依 brief 規劃整套製作：Higgsfield 生素材 → Blender 建 3D → After Effects 合成。
- 交付可繼續編輯的 AE／Premiere 專案，而不只是壓平的 MP4。

### [MartLLM](MartLLM.md)

AI 模型市集的 MCP server 與 Claude 外掛：一個帳號、一份預付餘額，讓 Claude、ChatGPT、Cursor 列模型、先報價，再生成影片、圖片、音樂與語音。另有免帳號、只能查價的 `/mcp/public`。商業服務（外掛 MIT）。

可以做到：
- 在 Claude Code 或 Claude app 裡說一句話，agent 先報價、再生成影片並存檔。
- 生成前比較不同模型的價格與可用參數，不扣錢。

### [BeatDesign](BeatDesign.md)

本機跑的 AI 圖片／影片工作台，自稱開源版 Higgsfield：無限畫布上生成與比較素材，再接到瀏覽器內的時間軸剪輯、加字幕並匯出 MP4。開放 29 個 MCP tool，讓 Claude Code、Codex 等 agent 操作同一個專案。生成只接 BeatAPI（需自備 key）。Apache-2.0。

可以做到：
- 在畫布上用 GPT Image、Wan、Kling、MiniMax 等模型生成、分支、比較圖片與影片。
- 把生成結果排進時間軸，剪輯、疊 logo、上 SRT 字幕，局部片段用 AI 重做。
- 讓 agent 批次生成並排好時間軸，再由人在瀏覽器裡檢查與微調。

### [LibTV Skills](LibTV-Skills.md)

LiblibAI 旗下 AI 影片平台 LibTV 的官方 agent skill：把使用者的一句話原封不動送給 LibTV 後端 agent，由後端選模型（Seedance、Kling、Wan、NanoBanana、Midjourney 等）、寫 prompt、編排工作流，skill 只負責上傳參考素材、輪詢與下載成品。MIT（生成需 LibTV 會員積分）。⚠️ 不能指定模型與參數、後端會改寫 prompt；動手前不估算積分，有使用者回報一次短片就耗掉七成積分；repo 自 2026-03 後沒有更新。

可以做到：
- 讓 Claude Code、Codex、OpenClaw 一句話生圖、生影片、改影片，成品自動下載到本機。
- 一句話出短劇、MV、TVC 或產品展示片的初稿，再到 LibTV 畫布手動修。

### [Code Video Model](Code-Video-Model.md)

研究專案：文字先變成可編輯的 Three.js 場景程式，渲染成代理影片，再搭配參考圖交給影片模型生成，讓鏡位、動作、物理都能靠改程式控制。Apache-2.0。

可以做到：
- 用程式碼精準控制鏡頭與物體運動，再生成寫實影片。
- 修改場景後重跑，做同一場景的編輯版本。
- 用 CodeVideoBench 評測可控影片生成。

### [Index-AniSora](Index-AniSora.md)

bilibili 開源的動漫影片生成模型（IJCAI'25），V2 起以 Wan 系列為基底，V3 系列支援角色 360 度旋轉、任意幀推論、風格轉換與姿態／線稿／音訊引導。Apache 2.0。⚠️ 原清單給的是 cnb.cool 上的第三方鏡像，缺 V3，建議用官方 GitHub。

可以做到：
- 從立繪或關鍵幀生成番劇、PV、VTuber 等風格的動漫鏡頭。
- 產生角色轉身影片，輔助多角度一致或 3D 建模。
- 把現有影片轉成指定的動畫風格。

## 影片理解

### [claude-video（/watch）](claude-video（-watch）.md)

讓 Claude「看」影片的 skill：把影片網址或本機檔轉成帶時間戳的截圖與逐字稿。優先用原生字幕，沒有時可用本機 WhisperX 或雲端轉錄。MIT。

可以做到：
- 讓 agent 看教學影片、產品示範或錄影，整理成帶時間戳的摘要。
- 拆解參考影片的節奏、畫面與台詞。
- 檢查螢幕錄影裡的程式碼或 UI 變化；私人影片可全程本機處理。

### [hook-lab](hook-lab.md)

Claude Code skill：輸入 TikTok、Reels 或 Shorts 網址，拆解開場鉤子、腳本結構與爆紅原因。MIT。

可以做到：
- 研究競品或爆紅短影音的開場與結構。
- 把海外短影音的手法改寫成適合小紅書、視頻號的內容。
- 累積拆解紀錄，比較多支影片的共同模式。

## 虛擬主播 / 2D 虛擬形象

### [Keshin2D](Keshin2D.md)

在瀏覽器裡用 WebGL2 讓分層角色插圖動起來的 2D avatar：轉頭、視線、眨眼、22 種表情、麥克風對嘴、頭髮與飾品擺動，可用滑鼠、網路攝影機（內附 MediaPipe、可離線）或自動演出驅動，透明背景輸出到 OBS。只要 Python 與瀏覽器，不需 Live2D。另附 partsgen：讓 coding agent 用 Codex CLI 生圖，從一張角色圖做出自己的模型。MIT。⚠️ 做模型的流程只在 Windows 驗證、需 OpenAI 訂閱與 GPU，作者自承品質尚不穩定；OBS 上的運作也還沒驗證。

可以做到：
- 免安裝、離線地用滑鼠、臉部追蹤或聲音驅動 2D 角色，給直播或錄影用。
- 把一張原創角色圖交給 AI agent，拆成可動的模型。
- 參考 WebGL2 網格變形、表情 key shape 與瀏覽器內對嘴的實作。

### [Live2D Forge](Live2D-Forge.md)

一張角色插圖 → 分層 2K PSD → 單檔 `.k2d` 2D avatar，全自動拆圖層、綁定、品管，在瀏覽器用 WebGPU 播放（頭部轉向、髮束與布料物理、重打光、對嘴、網路攝影機追蹤）。拆圖可用 Gemini NanoBanana 3 API（不需 GPU）或 See-through（Colab 免費 T4／本機 24 GB GPU）。提供 macOS／Linux／Windows 預編譯 CLI。MIT。⚠️ 非 Live2D 官方，輸出自家 `.k2d` 格式、不能直接給 VTube Studio 用；2026-12 才發布 v0.1.0；nb3 與 VLM 審稿會把圖送到 Gemini／OpenAI，沒設 key 時會借用本機已登入的 codex／claude CLI。

可以做到：
- 一條指令把原創立繪做成可動的 2D avatar，放上網頁或直播。
- 沒有大顯卡也能用 API 把立繪拆成可綁定的分層 PSD。
- 參考「單圖 → 分層 → 自動綁定 → 自動品管」的完整流程與 WebGPU 角色渲染。

## 角色參考素材

### [AIモデル顔データベース](AI-Model-Face-Database.md)

日本創作者經營的免費 AI 人像參考圖庫：1,499 張 AI 生成的虛構人物照片，分正面大頭照（Face）與半身生活照（Styling），可依髮型篩選、下載原尺寸 PNG，用來餵給生圖／影片工具的角色參考功能，讓臉孔保持一致。CC0 1.0。⚠️ 只有年輕東亞女性；不公開模型與 prompt；網站請求勿直接轉載圖檔。

可以做到：
- 替 AI 短劇、MV 或廣告挑一張固定的虛構主角臉，不必用真人照片。
- 參考髮型、服裝與氛圍（Styling 分頁）。
- 當測試各家模型臉部保持能力的固定輸入。

## 作品與案例

### [PDoomVideo](PDoomVideo.md)

Claude Opus 5.5 在 Claude Code 裡生成的音樂 MV 原始碼，作者只給了角色設計和「每句歌詞都要有有趣畫面」兩項指示。⚠️ 未附授權檔。

可以做到：
- 參考 LLM 如何規劃長篇程式化動畫（分鏡文件、subagent 風格指南、分章節程式碼）。
- 學習 p5.js + headless Chrome 逐幀渲染、再用 ffmpeg 合成的做法。

### [Awesome Opus 5.5 Videos](Awesome-Opus-5.5-Videos.md)

收集社群用 Claude Opus 5.5「寫程式」做出的動畫影片與背後的 prompt：703 個 prompt，分動態設計、解說動畫、3D 場景、遊戲與互動四類，每個都連回創作者的原始貼文；其中 418 個在 Skillry 有重製版可並排對照。MIT（影片與 prompt 版權屬原作者）。⚠️ 約 3 成 prompt 只公開了一部分，且沒有附程式碼。

可以做到：
- 找現成的動畫 prompt，貼給 Opus 5.5 輸出成單一 HTML 檔再錄成影片。
- 依類型或技術（Canvas、SVG、Three.js、shader…）找靈感，用 `data/videos.json` 批次篩選。
- 比較不同人怎麼寫動畫類 prompt。

### [agent-demos](agent-demos.md)

同一份 prompt 一字不改交給不同模型與 coding agent（Claude Code、Codex、Antigravity、Devin），收集完整產出並排比較：23 個「全部用程式碼做」的題目（three.js 場景、程式繪製並配樂的動畫短片、遊戲、Blender／UE5 題目），每個產出附原始碼、成片、agent 筆記與記錄建置時間和環境的 `generation.json`。⚠️ 未附授權檔；多數題目只有 Sonnet 5.6 一個產出。

可以做到：
- 並排比較 Opus 5.5、Sonnet 5.6、Fable 5.2、GPT-6.2、Gemini 4 Neon 等在同一長任務上的成品（迪士尼世界、泰姬瑪哈陵各有 4 個產出與對照影片）。
- 拿高難度程式化影片／3D prompt 測自己的 agent。
- 參考 agent 實際交付的逐幀確定性渲染、擷取與配樂流程。

## 怎麼挑

- **給主題就要成片**：OpenMontage（功能最全）、MoneyPrinterTurbo（短影音量產）、OpenDirector（自架網頁工作室、有角色與分鏡）、ViMax（點子／劇本／小說都能轉，偏長片）。
- **要一個管理劇本、分鏡、素材一致性與生成任務的短劇製作後台**：Jellyfish。
- **已有劇本，只要分鏡提示詞**：PenShot；要動漫風格的鏡頭，模型可用 [Index-AniSora](Index-AniSora.md)。
- **有歌要做 MV**：AutoMV（AI 生成畫面與對嘴）；想用程式畫的參考 PDoomVideo。
- **想找 LLM 寫程式做動畫的範例與 prompt**：Awesome Opus 5.5 Videos（有完整原始碼的範例看 PDoomVideo）；想看**同一份 prompt 不同模型／agent 做出來的差別**，看 agent-demos。
- **數學、科學解說動畫**：Manim（新手可先用社群版 Manim CE）。
- **用 Python 腳本批次剪片、疊字幕、做自訂特效**：MoviePy（要最快的處理速度則直接用 ffmpeg-skill）。
- **產品發表片、動態設計**：HyperFrames、Remotion，或用 Cinetic、onetake 這類 skill 加上導演思維；手上有想模仿的參考片、要量出它的節奏與運鏡再畫新片，用 Moodreel。
- **剪現有素材**：本機用 ffmpeg-skill，要時間軸介面用 Palmier Pro，雲端用 ChatCut。
- **用 AI 生成畫面**：要在自己顯卡上跑開源影片模型用 WanGP，要動漫風格用 Index-AniSora；要一次接 30 多個商用模型、交付可編輯的 AE 專案用 Higgsfield MCP；要類似 Higgsfield 的畫布＋時間軸、但專案留在本機用 BeatDesign；已有 LibTV 會員、想一句話交給平台出片（不在意模型與 prompt 控制）用 LibTV Skills；要精準控制鏡位與物理用 Code Video Model（需 GPU 與多個外部 API）。
- **要一個在瀏覽器裡即時動的 2D 虛擬形象（直播、VTuber），或想從一張角色圖做出可動模型**：Keshin2D（WebGL2、可輸出到 OBS）；要全自動拆圖層、綁定並有布料物理與重打光，用 Live2D Forge（WebGPU，需 Gemini API 或 GPU）。
- **需要一張固定的虛構角色臉當參考圖**：AIモデル顔データベース（僅年輕東亞女性，CC0）。
- **讓 AI 看懂影片**：claude-video；專門拆短影音：hook-lab。
- **[SpokesX](SpokesX.md)**：多品牌空間的 AI 發言人行銷短影音工作台（商業付費 SaaS，年付 US$35/月起），同時於 `/tools` 提供 18 款免登入、零上傳的純瀏覽器影音預檢工具（含 YouTube `00:00` 章節與 Open Graph `og:video` 社群卡片生成器、`VideoObject` Schema 校驗器、`LUFS` 響度計算器與 SRT/VTT 字幕檢測器）。⚠️ 營運者未揭露公司名稱；素材會交給第三方 AI 業者，發佈功能需授權社群帳號；無免費試用，退費受限。
