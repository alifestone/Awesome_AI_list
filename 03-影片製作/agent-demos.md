# agent-demos

- **分類**：影片製作 / 作品與案例
- **連結**：https://github.com/RezAIT00/agent-demos

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：repo 標語為 *Fixed prompts for coding agents, and what different models built from them.* 個人帳號 RezAIT00 維護，2026-11-25 建立，最近一次推送 2026-12-02，查詢當下（2026-12-02）約 100 顆星、14 個 fork。⚠️ repo 沒有附授權檔。整個 repo 約 2.3 GB（含大量影片與圖片）。

## 概述

把同一份 prompt 一字不改地交給不同模型與 coding agent，收集每次產出的完整檔案，讓結果可以並排比較。題目多半是「全部用程式碼做」的作品：three.js 單一 HTML 場景、程式繪製並合成配樂的動畫短片、可玩的小遊戲，也有 Blender 與 Unreal Engine 5.8 的題目。

和只收 prompt 的清單不同，每個產出（generation）都附上 agent 交付的原始碼、成片影片、截圖、agent 自己寫的製作筆記，以及記錄模型、harness、推理強度、建置時間、GPU 與渲染細節的 `generation.json`。

## 核心功能／特色

- **23 個固定 prompt、31 個產出**（2026-12-02）。例如：
  - 紐約、迪士尼世界、1653 年阿格拉（泰姬瑪哈陵）的浮空島體素模型，three.js 單檔＋12–14 秒循環影片。
  - 動畫預告片、50 秒動漫打鬥、60 秒無對白動畫短片（全部用 Python 程式繪製並配樂）。
  - 光速只有 5 m/s 的夜街、真實冰晶模擬長出的雪花等物理題目。
  - 可玩的寫實第一人稱體素沙盒、暗黑奇幻城堡、用槍把灰色小鎮塗回彩色的遊戲。
  - Blender 撞擊測試影片、UE 5.8 曼哈頓城市與破壞工具。
  - 一個由 1 個 orchestrator 指揮 12 個 Sonnet agent 協作完成的太空射擊遊戲（agent swarm）。
- **比較的模型與 harness**：Sonnet 5.6（21 個產出，最多）、Opus 5.5、Fable 5.2（Claude Code、Devin）、GPT-6.2 Astra／Sol（Codex）、Gemini 4 Neon（Antigravity），以及沒有工具、只靠 API 一次回答的 Ergo 1.0（OpenRouter）。多數經 T3 Code 執行，推理強度多為 xhigh。
- **並排對照**：迪士尼世界、泰姬瑪哈陵各有 4 個產出，README 附 2×2 對照影片，以及程式行數、人物數量、渲染時間、影片大小、重複渲染是否逐位元相同的比較表。
- **紀錄完整**：`generation.json` 記錄時間軸、token 與費用（API 呼叫時）、失敗與修正過程；例如 Ergo 1.0 第一次直接拒做、第二次寫出有語法錯誤的程式，只給錯誤訊息修一輪，都有留下原始對話。
- **部分 prompt 設有前置考題**：Color Gun Town、Crash Test 要求 agent 先不用工具回答一個問題，才能開始建置。

## 安裝與使用方式

不用安裝。目錄結構：

```
prompts/<prompt-name>/
  prompt.md              交給每個模型的原文 prompt
  README.md              題目說明與各產出的成果比較
  generations/<model>-<harness>/
    generation.json      模型、harness、推理強度、日期、建置時間、GPU
    NOTES.md             agent 自己寫的製作筆記
    ...                  prompt 要求交付的檔案（HTML、影片、截圖、原始碼）
```

自己跑：開新的 agent session，把 `prompt.md` 原文貼上；有 `{{FOLDER}}` 佔位符就換成空的輸出資料夾。repo 歡迎依同樣格式補上新的產出或新題目。

整個 repo 很大，只想看單一題目可以用 sparse checkout，或直接在 GitHub 上瀏覽該題目的 README。

## 適用情境

- 比較不同模型與 coding agent 在同一個長任務上的實際成品，而不是只看跑分。
- 找「全程式碼做影片／3D 場景／遊戲」的高難度 prompt，拿來測自己的 agent 或模型。
- 參考 agent 交付的完整工作流程：three.js 場景用 `window.renderAt(t)` 逐幀確定性渲染、Playwright 擷取、ffmpeg 編碼、程式合成配樂。
- 研究 agent swarm、無工具一次回答等不同執行方式對結果的影響。

## 授權與成本

- ⚠️ **沒有授權檔**：預設保留所有權利，原始碼與影片不能假設可以自由重用或商用。
- 瀏覽免費；自己重跑需要對應模型的方案或 API 額度。題目普遍很長，單次建置時間從十幾分鐘到一個多小時，渲染常需要獨立顯卡（紀錄中多為 RTX 4070 Ti，也有 RTX 5090）。

## 限制與注意事項

- 多數題目只有 1 個產出（以 Sonnet 5.6 為主），真正能多模型比較的題目不多（迪士尼世界、泰姬瑪哈陵各 4 個，紐約、Leviathan Engine、Anime Impact Scene 各 2 個）。
- 每個模型每題通常只跑一次，結果有隨機性，不能當嚴謹的評測。
- 執行環境不完全一致（不同 harness、不同 GPU、部分是委派給子 agent 執行），比較時要看各自的 `generation.json`。
- 有些題目重現既有作品或真實地標品牌，例如一比一重建 Burger King 廣告並使用原廣告音訊、迪士尼世界模型；這些內容的權利屬原權利人。
- 新專案（2026-11 建立），題目與產出持續增加中。
- 功能描述來自 repo README 與 `generation.json`，未實際重跑任何題目。

## 相關工具

- [Awesome Opus 5.5 Videos](Awesome-Opus-5.5-Videos.md)：社群用 Opus 5.5 寫程式做的影片 prompt 清單，量大但沒有原始碼，也沒有跨模型比較。
- [PDoomVideo](PDoomVideo.md)：單一 Opus 5.5 程式化 MV 的完整原始碼與流程。
- [HyperFrames](HyperFrames.md)、[Remotion](Remotion.md)：把程式化動畫穩定輸出成影片的工具。
- [three.js](../04-設計---前端/three.js.md)：多數題目使用的 3D 函式庫。

## 資料來源

- https://github.com/RezAIT00/agent-demos （README）
- https://github.com/RezAIT00/agent-demos/tree/main/prompts/taj-mahal （對照表範例）
- https://api.github.com/repos/RezAIT00/agent-demos （repo 中繼資料）
- 各產出的 `generation.json`（disney-world、new-york、taj-mahal）
