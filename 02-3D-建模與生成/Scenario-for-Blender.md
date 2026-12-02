# Scenario for Blender

- **分類**：3D 建模與生成 / Blender × Agent（Blender 擴充：在視窗內用 Scenario 生成圖片、影片、3D、PBR 材質、音訊、360 環境，附本機 MCP server）
- **連結**：https://github.com/scenario-labs/blender-plugin （官方手冊：https://blender.scenario.com/ ；MCP 文件：https://mcp.scenario.com/docs ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Scenario（scenario.com，遊戲美術 AI 生成平台）官方維護的 Blender 擴充。repo 2026-08-30 建立，截至 2026-12-02 約 1.6k 星、175 fork，最近一次推送 2026-11-27，最新版本 v0.13.1（2026-11-12），有 CI 與 OpenSSF Scorecard／Best Practices 標章。官方自己標示 **Experimental**。擴充程式碼為 GPL-3.0-or-later，但所有生成都走 Scenario 雲端 API，需要帳號並消耗點數（Creative Units）。

## 概述

把 Scenario 平台的各種生成能力直接搬進 Blender：在 3D 視窗按 N 打開 Scenario 側欄（或用浮動 composer、展開的 Studio 視圖），選一條「lane」與模型、輸入提示詞、可附場景截圖或選取的網格當參考，先看點數估價再按 Generate，結果進 Generations 清單與輸出資料夾，可直接匯入場景、當貼圖或套到材質槽。

另一半是給 agent 用的：擴充內建本機 MCP server `scenario-blender`（預設 `http://127.0.0.1:9876/mcp`），一鍵加進 Claude Code、Codex、Cursor、Claude Desktop，讓 agent 讀取開著的場景並請求生成。也能 headless 跑：`blender --background scene.blend --command scenario_blender`。

## 核心功能／特色

- **Image**：文字或參考圖生成，結果可當貼圖或參考。
- **Video**：從提示詞、圖片或場景 playblast 生成影片。
- **3D**：生成網格；對選取的網格跑供應商的編輯任務，並把存好的編輯套回原網格。
- **Materials**：生成 PBR 貼圖組，明確指定套到某個材質槽。
- **Audio**：語音、音樂、音效，結果可加進 Sequencer。
- **Render Image／Render Video**：拿場景截圖或時間軸擷取＋風格參考出成品圖／影片；Render Video 附攝影機路徑規劃。
- **Blockout**：把一段文字場景描述變成灰模（greybox）佈局，再細修或重建。
- **Environment**：生成 360 全景、HDRI 與放大，直接套到 World。
- **Film tasks**：用 JSON 配方產出鏡頭、時間軸、審片場景與匯出影片。
- **Studio 視圖**：跑 Scenario workflows、瀏覽與整理 Library 素材；Generations 可看本機結果與雲端專案歷史。
- **本機 MCP**：agent 可讀場景、請求付費生成；執行任意 Python 是另外的 opt-in 權限，預設關閉。官方另有不需要 Blender 的雲端 MCP（mcp.scenario.com），管 collections、訓練、workflows、用量，兩者可同時接。

## 技術架構或運作原理

- Blender Python 擴充（Blender 5.0+），內附釘版本的 Scenario SDK wheels。
- 生成全部送到 `https://api.cloud.scenario.com`：編輯參數時就會送提示詞與參數做估價；上傳參考會送出檔案、場景截圖或匯出的網格。
- 登入可用瀏覽器「Sign in with Scenario」（session 存在擴充私有資料夾），或在偏好設定填 API key＋secret（存在 Blender 偏好設定，不是 OS keychain），也可改讀環境變數。
- 本機工作狀態用 SQLite 保存，生成任務可在重開後接續。

## 安裝與使用方式

因為需要外部帳號與付費，官方說明它不符合 extensions.blender.org 的條款，所以走自家擴充倉庫：

1. Edit > Preferences > System > Network 打開 **Allow Online Access**。
2. Get Extensions > Repositories > **Add Remote Repository**，填 `https://blender.scenario.com/repo/index.json`。
3. 在 Get Extensions 找到 Scenario 安裝。
4. 到 Scenario 網站 Organization settings > API Keys 建立 key 與 secret，貼進 Add-ons > Scenario，按 **Test connection**，設定 Output Folder。

也可以從 GitHub releases 下載 `scenario-<version>.zip` 用 Install from Disk 安裝（附 `SHA256SUMS` 與 `gh attestation verify` 驗證方式），但 ZIP 版不會自動更新，且不要和倉庫版同時安裝。

接 agent：在 **Agents (MCP)** 面板按對應的 **Connect**，會以 `scenario-blender` 名稱加進 Claude Code 等用戶端。

## 適用情境

- 在 Blender 裡直接生成貼圖、PBR 材質、HDRI，不用在網頁和 Blender 之間來回搬檔。
- 用 Blockout 從一段描述快速搭出關卡或場景灰模，再用 Render Image／Video 拿灰模出概念圖或分鏡影片。
- 讓 Claude Code 透過 `scenario-blender` MCP 讀場景、生成素材並放進場景，和 MCP for Blender 這類「寫 Python 操作 Blender」的 MCP 互補。
- 已經在用 Scenario 平台（含自訓模型）的遊戲團隊，把同一套風格帶進 3D 流程。

## 授權與成本

- **擴充本身**：GPL-3.0-or-later。
- ⚠️ **生成要付費**：需要有 API 權限的 Scenario 帳號，每次生成與提示詞輔助都消耗 Creative Units；費用依模型、參數、參考而定，按 Generate 前會顯示估價。官方提到失敗的生成任務會退點。
- 各生成模型（Seedance、Minimax、Wan 等第三方模型）的使用條款依 Scenario 平台而定，本次未逐一查證。

### Scenario 平台本身包含什麼

擴充只是 Scenario 平台的其中一個入口。平台內容如下（2026-12-02 查自官網首頁、定價頁、說明中心與 API 文件首頁）：

- **生成**：圖片（生成、編輯、放大、拆圖層、去背、轉向量、無縫貼圖、天空盒）、影片（分鏡出鏡頭、換風格、延長、首尾幀、放大、重新裁切、對嘴）、3D（單圖 → 有貼圖的模型 → 自動綁骨，可輸出 GLB／OBJ／FBX／STL／VOX 附 PBR 貼圖）、音訊（音效、音樂、語音）。
- **自訂模型**：上傳 10–30 張圖訓練風格，或 5–15 張訓練角色／物件，約 30 分鐘到數小時完成；可合併多個 LoRA。
- **Nodes／Agents**：在畫布上用節點串模型與工具，再發布成 app 或 workflow；Node Agent 依需求描述自動建節點圖，Genie 是 app 內助手。
- **API／MCP**：REST API 附 TypeScript、Python SDK（生成、素材、訓練、webhook）；雲端 MCP（mcp.scenario.com）可接 Claude Code、Codex、Cursor；另有開源 skills 讓 agent 操作 Blender、Maya、ZBrush、Unreal、Unity。
- **模型**：官方寫「750+ 模型、50+ 家供應商」，包括 Google、OpenAI、ByteDance、快手、Runway、ElevenLabs、BFL、Luma、MiniMax、阿里巴巴、騰訊、Meshy、Tripo、Ideogram、xAI 等，另有 Scenario 自家放大與綁骨模型。清單常變動。

| 方案 | 每月點數 | 月繳 | 重點 |
| --- | --- | --- | --- |
| 免費 | 每日 50 點 | $0 | 產出僅限個人與試用，不能商用 |
| Starter | 1,500 | $15 | 所有模型、單人、50 GB；不能訓練模型 |
| Pro | 5,000 | $45 | 可訓練自訂模型、優先佇列、慢速生成不限量、500 GB |
| Max | 10,000 | $75 | 最多 5 人工作區、團隊協作、可訓練編輯模型、1 TB |
| Enterprise | 依需求 | 洽談 | 人數不限、依用量計價、SSO/SAML、SOC 2、稽核紀錄、預算上限、模型白名單、浮水印、IP 偵測 |

- 年繳約省 33%。點數依模型與輸出設定扣，不能累積到下個月，可加購；官網未列每點折合多少錢。
- 付費方案都含完整商用授權，產出歸使用者所有；生成內容、模型與上傳檔預設只有自己的組織看得到，但提示詞與輸入會交給託管和模型供應商處理（清單見 trust.scenario.com）。
- ⚠️ 只有 Enterprise 在合約中保證內容不拿去訓練模型；Starter／Pro／Max 是否會被拿去訓練，本次讀到的頁面沒有寫。服務條款與隱私政策本次未讀，商用前請自行確認。

## 限制與注意事項

- 官方標示 **Experimental**，並要求使用前先讀 [Known limitations](https://github.com/scenario-labs/blender-plugin/blob/main/docs/KNOWN_LIMITATIONS.md)；該文件明說無頭測試通過不代表實機生成與所有桌面流程都驗收過，曾有 macOS 背景 SQLite 讀取當掉的紀錄。
- 只支援 Blender 5.0 以上。
- ⚠️ **本機 MCP 沒有認證**：同一台電腦上任何程式都能連上，並用你的帳號請求付費生成；不用時建議關掉。
- 估價階段就會把提示詞與參數送到 Scenario；匿名使用統計預設關閉。
- 需要網路，無法離線生成。
- 功能描述皆來自官方 README 與文件，本次未實際安裝測試。

## 相關工具

- 同資料夾：MCP for Blender（讓 agent 寫 Python 操作 Blender，可與本擴充的 MCP 同時接）、cc-blender-skill、AnyMachine；Meshy MCP Server、Hyper3D（其他雲端 3D 生成服務）；AssetFurnace（本機開源的 3D 資產生成）。
- [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/)

## 資料來源

- https://github.com/scenario-labs/blender-plugin （README）
- https://github.com/scenario-labs/blender-plugin/blob/main/docs/KNOWN_LIMITATIONS.md
- https://api.github.com/repos/scenario-labs/blender-plugin （repo 中繼資料、最新 release）
- https://www.scenario.com/ 、https://www.scenario.com/pricing （平台功能、模型、方案與價格）
- https://help.scenario.com/ 、https://docs.scenario.com/ （說明中心分類、API 文件首頁）
