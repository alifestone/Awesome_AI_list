# Charakuru（きゃらくる）

- **分類**：3D 建模與生成 / AI 生成 3D 資產（一張角色全身圖 → 綁骨、擺動、表情齊全的 VRM 1.0 虛擬形象，agent 用 Skills 一步步做）
- **連結**：https://github.com/nanocle/Charakuru （下載：https://github.com/nanocle/Charakuru/releases ；Tripo 官方介紹頁：https://www.tripo3d.ai/3d-tools/3d-avatar-maker-by-nano-charakuru ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：日本創作者 Nano（ナノ）的專案，由 Tripo 贊助。repo 2026-10-06 建立，截至 2026-12-08 約 2.5k 星、225 fork，最近一次推送 2026-12-06，最新版本 v2.0.0（2026-12-06）。舊名 AI Character Modeling Kit／ELYTH Avatar Kit／Chara Kit。**自訂的 source-available 授權，不是開源**（見「授權與成本」）。README 有日、英、韓、簡中四語版本。

## 概述

把一張角色全身圖做成 VRM 1.0 虛擬形象的工具包。由兩部分組成：在自己電腦上啟動、用瀏覽器操作的**製作 App**，以及給 AI agent（Claude Code 或 Codex）照著做的**製作流程 Skills**。

製作分成七個步驟。agent 依 Skills 生成多視角圖、用 Tripo 做 3D 模型、拆件組裝、綁骨與擺動物、做表情；每做完一步就停下，結果顯示在 App 裡，由使用者檢查、指出要修的地方，再要求下一步。全程由 agent 操作 Blender，使用者不需要自己開 Blender。

成品可匯出含骨架、擺動物（spring bone）與表情的 VRM 1.0 檔，用在直播軟體、VRM 檢視器與其他支援 VRM 的應用。

## 核心功能／特色

- **七步驟流程**：
  1. 素材：載入角色圖，寫下要保留的特徵（例如左右眼不同色）。
  2. 圖片：agent 畫出頭與身體各四個方向（共 8 張，身體為 T-pose），可圈選單張要求重畫。
  3. 網格確認：用 Tripo（Tripo Studio MCP 的 multiview to model）各生成頭與身體網格，可只重做頭或只重做身體；這一步先不上貼圖以節省點數。
  4. 頭身比例：agent 拆件、分類、Smart UV、4K 貼圖、組裝；使用者在 App 調整頭與身體的大小與位置。
  5. 綁骨：標準骨架、權重，以及頭髮、裙子等擺動物骨架與碰撞體；用滑桿動關節檢查變形。
  6. 表情：笑、怒、哀、驚、眨眼、wink 與 A／I／U／E／O 嘴型，可逐個要求重做。
  7. 試駕：播走路、待機等動作（也能載入自己的 VRMA），填 VRM 模型資訊後標記完成。
- **成品規格**：約 10 萬面，使用 Tripo Smart Mesh 產生的四邊面為主網格，布線乾淨、適合在 Blender 裡再編輯，也夠輕，可用在遊戲或跳舞影片。
- **完成後修改**：「Request」畫面可針對完成的角色要求改顏色花紋、小形狀、擺動物、新增或修正表情，並附上目前畫面截圖；也能保留原角色、複製一份重做某一步。
- **資料在本機**：角色自動存在套件資料夾外（Windows `%APPDATA%\Charakuru\characters`、macOS `~/Library/Application Support/Charakuru/characters`），更新套件不會遺失。
- **介面**：日／英／韓／簡中切換、亮暗主題、可選 Claude 或 Codex、圖片可用 Tripo 生成或自己的生圖方式。

## 技術架構或運作原理

- App 是 Node.js（≥ 22）的本機伺服器，只綁 `127.0.0.1`（預設 port 8766，被占用時往後找），前端用 Three.js、three-vrm、three-vrm-animation 預覽。
- `skills/` 內有 8 個 Skills：`character-images`、`tripo-agent-workflow`、`avatar-rigging`、`avatar-weight-transfer`、`avatar-spring-setup`、`avatar-expression-authoring`、`avatar-free-edit`、`charakit-project`。Skills 寫的是作者實測過的順序與參數，agent 照做，形狀判斷（部件角色、分類、擺動範圍）靠看圖，判斷後的處理交給腳本。
- `scripts/` 是一組 Node 與 Blender Python 腳本（綁骨、權重轉移、spring 碰撞體、表情遮罩與轉移、MToon 匯出、VRM 表情驗證等）。
- Tripo 一律透過 Tripo Studio MCP 呼叫（不靠操作網頁），有固定的 idempotency key 規則，避免重送時重複扣點；Skills 規定簽名 URL 與上傳授權不寫進檔案或 log。用 Claude Code 時另外用 Claude in Chrome 在 Tripo Studio 生圖。
- App 在 agent 工作時會即時顯示步驟與進度，可中途「Stop the work」，該步驟會回到要求前的狀態；一次只處理一個角色。

## 安裝與使用方式

需要 Windows 或 macOS、Claude Code 或 Codex、Tripo Studio 帳號（生成 3D 會用掉 Tripo 點數），以及一張有使用權的角色全身圖（PNG／JPEG／WebP）。agent 會檢查並準備 Node.js 22+、Blender 5.2+、VRM Add-on for Blender、Tripo Studio MCP（登入要自己做），以及 Claude Code 用的 Claude in Chrome。

最簡單的方式是直接請 agent 裝：

```text
Set up the kit from https://github.com/nanocle/Charakuru and start the app.
```

手動安裝：

1. 到 Releases 下載 `charakuru-<版本>-….zip`（GitHub 自動附的「Source code」ZIP 不含套件本體）。
2. 解壓到不在同步資料夾（OneDrive、Dropbox、iCloud Drive）內的短路徑，例如 `C:\charakuru` 或 `~/charakuru`。
3. 用 `start-windows.cmd`／`start-mac.command` 或 `npm start` 啟動，App 會開在 `http://127.0.0.1:8766/app/`。
4. 每一步在 App 右下角按要求按鈕（例如「Request the images」），複製要求文字貼到 Claude Code 或 Codex 送出。

## 適用情境

- 有原創角色的插圖，想做成能直播、能跳舞的 VRM 虛擬形象（VTuber、VRChat 類用途、VRM 對應的應用）。
- 想要可再編輯的四邊面網格，而不是一次生成、難以修改的三角面模型。
- 想研究「agent + Skills + 本機 App 逐步審核」這種把長流程 3D 製作拆成可檢查步驟的做法。

## 授權與成本

- **Charakuru Source-Available License v2.0（2026-12-06）**，明確寫「不是開源授權、也不是 MIT」：
  - 個人與商業使用都免費，可私下修改、複製。
  - 年營收或累計募資達 1 億日圓以上的公司，商業使用前需另簽協議。
  - 做出來的模型歸使用者，可販售與散布（含 BOOTH、ELYTH）。
  - 目前不允許再散布套件，或整合進其他產品／服務；不可單獨抽出內附素材（如表情遮罩、姿勢資料）帶走或再散布。
  - 內附的 Three.js、fflate、three-vrm、Orbitron 字型等仍依各自授權。
- **成本**：Tripo 點數（生成頭、身體網格與貼圖；重做會再花點數）加上 agent 的訂閱或 token。README 附有 Tripo 首次訂閱的邀請連結（首月折扣與加贈點數）。

## 限制與注意事項

- 只支援 Windows 與 macOS；必須有 Tripo Studio 帳號與點數，3D 生成不能換成本機模型。
- 不接受 Pull Request（只收 Issue）；作者說明仍在開發中。
- 套件放在同步資料夾或過長路徑下可能失敗；防毒軟體可能把啟動器或 Blender 隔離。
- 素材圖需自己有使用權；用別人的角色做 VRM，產出的使用權要自行確認。
- 本次對 v2.0.0 發布包做了淺層靜態檢查：伺服器只監聽 `127.0.0.1`，對外網路只透過 Tripo Studio MCP，子程序只用來開 Blender、瀏覽器與檔案總管，未發現混淆程式碼或可疑外連。功能描述來自官方 README 與 Skills，未實際安裝測試。

## 相關工具

- 同資料夾：AssetFurnace（本機生成綁骨會動的遊戲角色，輸出 GLB）、Hyper3D、Meshy MCP Server（雲端生成到綁骨動畫）、MCP for Blender（agent 操作 Blender 的底層連線）。
- [🎬 影片製作](../03-影片製作/) 的 Keshin2D（2D 版的 PNGTuber／VTuber 角色）。
- [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/)

## 資料來源

- https://github.com/nanocle/Charakuru （README、LICENSE、THIRD_PARTY_NOTICES）
- https://api.github.com/repos/nanocle/Charakuru （repo 中繼資料、releases）
- v2.0.0 發布包 `charakuru-2.0.0-2026-12-06T10-31-10-566Z.zip`（Skills、腳本、伺服器程式碼）
