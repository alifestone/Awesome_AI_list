# AssetFurnace

- **分類**：3D 建模與生成 / AI 生成 3D 資產（文字或圖片 → 貼圖、綁骨、會動的遊戲角色，本機一條龍）
- **連結**：https://github.com/Bingeljell/image-to-3dlab （官網：https://assetfurnace.com ；使用教學：https://assetfurnace.com/blog/how-to-use-assetfurnace ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Bingeljell 個人開源專案，原名 *Image to 3D Lab*，repo 名稱沿用 `image-to-3dlab`。2026-08-02 建立，截至 2026-12-02 約 1.3k 星、147 fork，最近一次推送 2026-11-27，最新版本 v0.6.0（2026-11-18），更新頻繁。整套 app 為 Apache-2.0，但它呼叫的各個 3D 生成模型各有授權（見「授權與成本」）。另有付費雲端版 AssetFurnace Cloud。

## 概述

AssetFurnace 是一個在自己電腦上跑的 3D 資產「工作室」：輸入一句話、一張圖或一個現成模型，它依序做出參考圖、生成 3D 模型、清理成遊戲可用的大小、自動綁骨，再套上動作，最後輸出 GLB，可直接放進 Godot、Unity、Unreal、Blender、three.js。定位是 Tripo、Meshy 這類雲端服務的本機開源替代品：本機使用時不上傳、沒有點數限制。

它本身不是新的 3D 生成模型，而是把 Pixal3D、TRELLIS.2、Hunyuan3D、Stable Fast 3D 等開源模型包在同一個網頁介面與 CLI 後面，補上原始模型沒有的後處理步驟。特別照顧 Apple Silicon：TRELLIS.2 與 Hunyuan3D 在 Mac 上跑的是 MLX／Apple Silicon 移植版。

## 核心功能／特色

- **文字到會動角色**：沒有圖時先用本機 FLUX.2 klein 4B（Apache-2.0，或選 Qwen-Image 2.1）生成參考圖，再接 3D。
- **六種 3D 後端**：Pixal3D（C++/GGML，官方推薦，一次生成不需重新上色）、Hunyuan3D-MLX（兩種組合）、Hunyuan3D-2.1（NVIDIA，24 GB+）、TRELLIS.2、Stable Fast 3D。
- **Finish（遊戲化）**：把約 30 MB 的生成模型減面、壓縮成輕量模型，附真實身高比例、道具直立、手機尺寸貼圖。
- **Pixel Match**：把原圖真實像素投影回模型表面，文字、Logo、臉在減到約 5k 面後仍清楚（目前預設只對 Pixal3D 開啟）。
- **Front + back**：可額外生成角色背面圖，讓形狀與貼圖的背面不是用猜的（額外下載 6.6 GB）。
- **自動綁骨與動作**：SkinTokens 擬合骨架與權重，21 種動作預設（走、跑、跳、跳舞、踢等），可選 Unity Humanoid 骨骼命名；可一鍵匯出 Roblox Studio 用模型。
- **Prop sheets**：一張 3×3 道具圖一次拆成九個獨立、直立、帶三級 LOD 的遊戲道具。
- **修補工具**：Fix a spot（刷補破洞、凸起）、Hero face（重建頭部）、Skins（同一模型換貼圖）。
- **MCP server**：Claude Code、Codex、Cursor 等 agent 可以生成、檢查、調整資產；agent 不能未經同意下載權重，也不能刪除或改名資產。
- **授權紀錄**：每個輸出檔都記錄背後用到的模型授權，方便判斷能不能商用。
- **Add-ons**（0.6.0）：可安裝別人做的擴充工具，也能自己寫。

## 技術架構或運作原理

- 本機網頁 studio（Library、3D 檢視器、Steps 面板）＋同一套 CLI；**Create** 會自動跑完整條流程，也可以在任一步停下，關掉分頁流程仍會繼續。
- 流程：參考圖（FLUX.2 klein／Qwen-Image）→ 去背 → 3D 後端生成網格與貼圖 → Finish 減面壓縮＋Pixel Match → SkinTokens 綁骨 → 套動作 → 匯出 GLB。
- 硬體：Mac（Apple Silicon）、NVIDIA（Linux；Windows 測試有限）、AMD（Linux + ROCm，只有 Pixal3D 可用，第一次要編譯 10–20 分鐘；官方在 RX 7900 XTX 與 Ryzen AI Max+ 395 驗證過）。TRELLIS.2、Hunyuan3D-2.1 依賴 NVIDIA 專用擴充，AMD 不提供。

## 安裝與使用方式

```bash
# Mac (Apple Silicon) / Linux
curl -fsSL https://assetfurnace.com/install.sh | bash
```

```powershell
# Windows（測試有限）
irm https://assetfurnace.com/install.ps1 | iex
```

安裝腳本很短，官方建議先讀過 repo 裡的 `install.sh`／`install.ps1` 再執行。它會安裝程式碼與 Python 3.11 並開啟 studio，**不會下載任何模型權重**；權重要在 **Setup & Status** 裡逐一選擇，會先顯示大小與授權並詢問。之後在安裝資料夾用 `./lab`（Windows 為 `.\lab`）啟動。

使用：**Setup & Status** 選一個 3D 後端（建議 Pixal3D，約 8.4 GB）→ 按 **+ Create** 輸入一句話 → **Make it**。參考圖最好是全身、A-pose、張開手、乾淨背景、偏柔和 3D 渲染風格。

接到 Claude Code：

```bash
claude mcp add assetfurnace -- ~/image-to-3dlab/lab mcp
```

## 適用情境

- 獨立遊戲開發：從一句話做出綁好骨、會走會跑的角色 GLB，直接進 Godot／Unity／Unreal／Roblox。
- 一次產出一整組風格一致的道具（Prop sheets），附 LOD。
- 在 Mac 上本機跑 TRELLIS.2／Hunyuan3D，不想自己處理移植與相依套件。
- 讓 Claude Code 等 agent 透過 MCP 反覆生成、檢查、微調 3D 資產。

## 授權與成本

- **App 本身**：Apache-2.0，本機使用免費、無點數。
- ⚠️ **各後端模型授權不同**，商用前要看實際用了哪個：
  - Pixal3D：程式碼與 flow 權重 MIT；內含的 DINOv3 編碼器採 DINOv3 License。
  - TRELLIS.2：MIT＋DINOv3 License。
  - Hunyuan3D（MLX 或 2.1）：權重採騰訊混元社群授權（不適用歐盟、英國、南韓）。
  - Stable Fast 3D：Stability AI Community License（年營收超過 100 萬美元須企業授權），權重需申請。
  - 參考圖：FLUX.2 klein 4B 為 Apache-2.0；Qwen-Image 依 Qwen 官方聲明。
- **AssetFurnace Cloud**（付費選項）：沒有大顯卡時用雲端生成，官方標示每個角色 20 美分；前 100 位有創始價（$1 預約、鎖價 6 個月）。本次未深入查證雲端方案細節。

## 限制與注意事項

- 個人主導的新專案（2026-08 建立），版本迭代快，介面與功能可能常變。
- 安裝方式是 `curl … | bash`，執行前建議先讀腳本。
- 模型權重大（Pixal3D 約 8.4 GB、Hunyuan3D-2.1 約 19.5 GB、TRELLIS.2 約 15 GB，Front + back 另 6.6 GB），TRELLIS.2 在 Mac 上設定約需 1 小時。
- 綁骨與動作只適用人形角色。
- Windows 支援仍在測試；Windows 上目前沒有 TRELLIS.2 與 Hunyuan3D-2.1。
- TRELLIS.2 遇到平面／向量插畫風格的圖可能嚴重偏色，官方建議用照片或柔光 3D 風格參考圖。
- 預設會送匿名使用統計，可在 About 關閉。
- 生成品質仍取決於底層模型；功能描述皆來自官方 README 與教學。

## 相關工具

- 同資料夾：TRELLIS.2、Hunyuan3D 2.1、Stable Fast 3D（AssetFurnace 可用的後端）；Meshy MCP Server、Hyper3D（雲端付費的同類一條龍服務）；MCP for Blender（後續在 Blender 細修）。
- [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/)（把產出的角色放進遊戲）

## 資料來源

- https://github.com/Bingeljell/image-to-3dlab （README）
- https://api.github.com/repos/Bingeljell/image-to-3dlab （repo 中繼資料、最新 release）
- https://assetfurnace.com/blog/how-to-use-assetfurnace （官方使用教學）
