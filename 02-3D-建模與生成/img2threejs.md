# img2threejs

- **分類**：3D 建模與生成 / AI 生成 3D 資產（coding agent skill：一張參考圖 → 純程式碼、程序化的 Three.js 模型）
- **連結**：https://github.com/img2threejs/img2threejs （展示廊：https://img2threejs.io/ ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：repo 2026-07-15 建立（原為 hoainho/img2threejs，後移到 img2threejs 組織），截至 2026-12-03 約 22.5k 星、1.9k fork，最近一次推送 2026-12-01，最新版本 v2.0.1（2026-11-05）。Apache-2.0。README 列有 MiniMax、Atlas Cloud、Tripo、Hyper3D 等贊助商。

## 概述

給 Claude Code、Codex、OpenCode 或 Hermes 用的 skill：丟一張物件或角色的參考圖，agent 不做攝影測量、不抽網格、也不下載現成素材，而是**用 TypeScript 寫出一個 `THREE.Group` 工廠函式**，以基本幾何、程序化 shader 與生成的幾何體把物件「用程式碼重建」出來。產出帶有 pivot、socket、collider 等執行期階層，可以直接拿去做動畫。

重點在「品質閘門」與「省 token」：確定性的 Python 腳本負責驗證與把關，模型 token 只花在看圖比對上。

## 核心功能／特色

- **分階段雕塑流程**：參考圖 → 評估與 spec → 依 `blockout → structural → form → material → surface → lighting → interaction → optimization` 一次生成一個 pass，每個 pass 渲染後用 agent 視覺與參考圖並排比對，沒過門檻就自我修正。
- **細節清單優先**：生成前先列出 `detailInventory`（光澤、倒角、螺絲鉚釘、刻線或彩繪線條、輪廓、汙漬磨損），每個細節都得對應到實際零件或材質；嚴格模式下清單不完整就不准開始生成。
- **物件／角色分流**：主體分成 `object`、`character`、`hybrid`；角色走解剖比例軌道（頭身比、臉部特徵點、姿勢），動物可指定四足體型。
- **人物相似度最大化（選用）**：把參數化模板擬合到圖片特徵點、去光照、對齊相機，再把照片投影到網格上；會回報各區域信心度，必要時要求更多視角。
- **多視角剪影雕刻（選用）**：用至少兩張正交剪影求交，做出體素網格，看不到的部分標成低信心而不是亂補。
- **材質參考流程**：每個可見材質區域裁切分析、對照版本化的 Three.js 材質庫、固定視角渲染，逐區比對通過才採用。
- **可續跑**：`forge/state.py` 記錄有證據的檢查清單，`forge/next.py --state` 可跨 session 接續。
- **外掛**：另有 `img2` 外掛框架，公開外掛包括 character（從 GLB 建骨架、綁骨、動作設計、12 項綁骨檢查）、cs2（CS2 武器與手套造型重建）、img2glb（透過託管的 TRELLIS Space 生成 GLB 網格）、hello-cube（範例）；environment 外掛為私有，需授權。

## 技術架構或運作原理

- 產出是 TypeScript 的 Three.js 程式碼，不是網格檔；展示廊裡每個模型都是在瀏覽器即時執行的程式碼，可以看原始碼。
- 驗證、閘門、相機批次、雜湊、manifest 由 Python（3.10+，只用標準函式庫）處理，但渲染以目標瀏覽器裡的 Three.js 為準。
- agent 中立：文件中的「agent 視覺」「agent 瀏覽器工具」用宿主提供的能力（原生讀圖、瀏覽器 MCP、專案預覽或使用者提供的截圖）。
- 完整流程圖、閘門、自我修正與省 token 的設計見 repo 的 `docs/ARCHITECTURE.md`。

## 安裝與使用方式

需要 Node.js ≥ 18、Git、Python ≥ 3.10，以及 Claude Code、Codex、OpenCode 或 Hermes 其中之一。

```bash
npx --yes img2threejs@latest install   # 把 skill 連結到偵測到的所有 agent
npx --yes img2threejs@latest doctor    # 檢查安裝狀態
```

重開 agent 後，在 Claude Code 附上圖片並呼叫：

```text
/img2threejs Rebuild the object in ./reference.png as a procedural Three.js model.
Keep its proportions, silhouette and colours. Follow the quality gates.
```

需要外掛時再另外裝 `img2` 框架（`npx --yes @img2threejs/img2@latest install --yes`，再 `img2 add character --yes` 等），官方建議不要全部都裝。README 另有一段「Driving it harder」範本，教你把保真度、材質、執行期 pivot、閘門要求寫進提示詞。

## 適用情境

- 網頁或 Three.js 遊戲需要輕量、可程式控制的道具或角色，不想載入大型 GLB。
- 要讓模型的零件能動（門、輪子、武器部件），需要乾淨的 pivot 與 socket 階層。
- 想研究 coding agent 怎麼靠「寫程式 + 渲染比對」做 3D，而不是靠 3D 生成模型。
- 需要網格檔時，可搭 img2glb 外掛或改用 TRELLIS.2、Hunyuan3D 這類圖生 3D 模型。

## 授權與成本

- **主 repo**：Apache-2.0。
- 本身不呼叫付費 API，成本主要是 agent 的 token；官方強調設計上盡量省 token，也提供「低 effort、跳過展示合成」的省錢寫法。
- 外掛各自有授權與相依（例如 img2glb 依賴託管的 TRELLIS Space），本次未逐一查證。

## 限制與注意事項

- 是「用程式碼近似重建」，不是精確掃描；單張圖無法保證 100% 相似，看不到的區域靠推測（官方會標出推測區域與信心度）。
- 品質很依賴宿主 agent 的看圖能力與能否渲染截圖；複雜物件要跑多個 pass，token 與時間成本不低。
- `doctor` 只檢查安裝，不代表外觀相似度或動畫品質。
- ⚠️ 展示廊包含 Groot、Lee Sin、CS2 武器造型等第三方 IP 的重建示範；用它重建受版權或商標保護的角色與物件時，產出的使用權要自行確認。
- 功能描述皆來自官方 README，本次未實際安裝測試。

## 相關工具

- 同資料夾：TRELLIS.2、Hunyuan3D 2.1、Stable Fast 3D、AssetFurnace（生成網格檔的圖生 3D 路線）；Meshy MCP Server、Hyper3D（雲端 3D 生成）。
- [🎨 設計 / 前端](../04-設計---前端/) 的網頁 3D（three.js）。
- [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/)

## 資料來源

- https://github.com/img2threejs/img2threejs （README）
- https://api.github.com/repos/img2threejs/img2threejs （repo 中繼資料、最新 release）
- https://img2threejs.io/ （展示廊）
