# Live2D Forge

- **分類**：影片製作 / 虛擬主播 / 2D 虛擬形象（一張插圖 → 分層 PSD → 可動 2D avatar，附 WebGPU 播放器）
- **連結**：https://github.com/pengx17/live2d-forge
- **線上展示**：https://live2d-forge.pages.dev （流程說明）／ https://live2d-forge.pages.dev/stage/ （WebGPU 舞台）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：pengx17 的開源專案，2026-12-02 建立、2026-12-10 發布 v0.1.0，約 450 stars，仍在密集更新。MIT。CLI 用小眾系統語言 [Pion](https://github.com/AFK-surf/pion) 寫成，提供 macOS（Apple Silicon）、Linux（x86_64／arm64）、Windows x64 預編譯檔。與 Live2D Inc. 無關，不含 Cubism SDK；輸出的是自家 `.k2d` 格式，不是 Live2D Cubism 的 `.moc3`。

## 概述

Live2D Forge 把**一張角色插圖**變成分層的 2K PSD，再編譯成單一檔案的 `.k2d` 2D avatar，在瀏覽器裡用 WebGPU 播放：頭部 3D 轉向、頭髮與衣服擺動、對嘴，以及可選的網路攝影機臉部追蹤。效果類似 Live2D，但從拆圖層、綁定到打包全自動，不需要手動在 Cubism 裡建模。

播放器的頭部投影、髮束慣性與 key shape 眼皮，作者寫明是以 [Keshin2D](./Keshin2D.md) 為核心參考，改寫成純 WebGPU 並加上重打光、布料／肢體物理等。

## 核心功能／特色

- **一條指令端到端**：`run` = `prep`（去背、正規化、VLM 審圖）→ `decompose`（拆圖層）→ `verify`（檢查）→ `build`（綁定並打包 `.k2d`）
- **兩種拆圖後端**（下游共用同一套編譯器與播放器，`build` 會自動判斷 PSD 來源）：
  - `--backend nb3`：用 Gemini NanoBanana 3 API，不需 GPU，約 35～60 層，眼睛、髮束、外套片、飾品拆得較細
  - `--backend seethrough`：用 See-through（SIGGRAPH 論文，Apache-2.0）在 Colab 免費 T4 或本機 24 GB GPU 跑，零 API 費用，約 31～37 層
- **自動品管**：像素與幾何完整性檢查、VLM 視覺審稿（原圖／PSD 合成／差異熱圖並排評分）、`verify --self-test` 用合成缺陷檢查驗證器本身，以及 headless WebGPU 截圖的發布關卡
- **WebGPU 播放器**：`stage/k2d/k2d_stage_player.js` 直接載入 `.k2d`，60 fps；有 PBR 重打光、接觸陰影、髮束與布料物理、呼吸待機動作；MediaPipe 臉部追蹤在瀏覽器內執行（自架 WASM）
- **全身圖支援**：`--full-body` 會為雙腳、裙擺等建立下半身綁定
- **其他工具**：`gen-voice`（Edge TTS＋FFmpeg 產生語音與對嘴軌）、`diff-panel`（前後比較圖）、`probe`（檢視圖片／PSD／`.k2d`）
- **跨引擎**：`.k2d` 與 PSD 也能用 [LivLiv Player](https://github.com/livliv-dev/player)（Apache-2.0）在 WebGL2 瀏覽器播放

## 技術架構或運作原理

- **CLI**：Pion 原生程式，自己處理 PSD 讀寫、PNG／JPEG／WebP 編解碼、影像處理、網格生成與 `.k2d` 打包；有 `cwebp` 時用有損 WebP 縮小材質
- **NB3 後端**：先產生 6 張感知圖（clay、部位分割等），再對原圖做「單跳多尺度」裁切，每次請模型拆不超過 6 層，避免多次 image-to-image 串接把筆觸洗掉；自動補一張閉眼參考圖做眨眼
- **See-through 後端**：Colab 腳本跑語意分層＋偽深度，再由 CLI 組成 PSD
- **播放器**：原生 ES modules、不需打包工具；WGSL 著色器
- **本機預覽／QA**：Node.js 22＋Chrome／Edge（WebGPU），`site serve`、`site qa`

## 安裝與使用方式

### 預編譯檔（建議）

到 [Releases](https://github.com/pengx17/live2d-forge/releases) 下載對應平台的壓縮檔：

```bash
# 範例：macOS Apple Silicon
curl -fsSL https://github.com/pengx17/live2d-forge/releases/latest/download/live2d-forge-v0.1.0-darwin-arm64.tar.gz | tar -xz
./live2d-forge-v0.1.0-darwin-arm64/live2d-forge --help
```

### 不用 GPU（NanoBanana 3）

```bash
export GEMINI_API_KEY="your-key"
./live2d-forge run portrait.png -o avatar.k2d --backend nb3
```

### 免 API 費用（See-through，Colab／本機 GPU）

```bash
./live2d-forge prep portrait.png -o clean.png --vlm auto
bash colab/run_seethrough_colab.sh my_char clean.png
./live2d-forge run clean.png -o avatar.k2d --backend seethrough --skip-prep \
  --seethrough-dir ./seethrough_out --seethrough-head-dir ./seethrough_head --vlm auto
```

### 從原始碼建置

需要 Pion 工具鏈（`pionc`、`qbe`，版本鎖在 `toolchain.toml`）：`pionc test && pionc build --release -o ./live2d-forge`。Windows 另需 Git Bash 與 MinGW-w64 跑 `scripts/bootstrap-windows.sh`。

## 適用情境

- 手上有一張原創角色立繪，想快速得到可動的 2D avatar 做直播、網頁或展示
- 沒有 24 GB 顯卡，想用 API 把立繪拆成可綁定的分層 PSD
- 研究「單圖 → 分層 → 自動綁定 → 自動品管」的完整流程設計
- 參考 WebGPU 2D 角色渲染（重打光、髮束／布料物理、頭部投影）的實作

## 授權與成本

- **授權**：MIT。See-through、BiRefNet、Real-ESRGAN、MediaPipe 等相依元件各自授權，見 README 的 Credits。
- **成本**：nb3 後端按 Gemini API 計費；See-through 後端可用 Colab 免費 T4。VLM 審稿可用 Gemini 或 OpenAI API。

## 限制與注意事項

- **非 Live2D 官方，也不輸出 Cubism 格式**：成品是 `.k2d`，要用它的 WebGPU 播放器（或 LivLiv Player）播放，不能直接匯入 VTube Studio 這類吃 `.moc3` 的軟體
- **專案很新**：2026-12 初才建立，只有 v0.1.0，CLI 指令與格式可能還會變
- **小眾工具鏈**：從原始碼建置要裝 Pion 編譯器；出問題時能參考的資源少
- **圖會送到外部服務**：nb3 後端與 `--vlm auto` 會把你的角色圖上傳給 Gemini／OpenAI；沒設 API key 時，`--vlm auto` 會自動找本機已登入的 `codex`、`claude`、`agy` CLI 來審圖，會消耗那些帳號的額度。不想外傳就用 `--vlm off` 加 See-through 後端
- **播放需要 WebGPU**：Chrome／Edge 較穩，其他瀏覽器支援不一
- 作者自己也提醒：VLM 綁定提示可能誤判部件，新建的模型要實際動起來檢查
- 餵進去的圖必須是你有權使用的圖

## 相關工具

- [Keshin2D](./Keshin2D.md)：Live2D Forge 播放器的核心參考；WebGL2、只需 Python＋瀏覽器、支援 OBS 輸出，但做模型要靠 Codex 生圖
- [AIモデル顔データベース](./AI-Model-Face-Database.md)：虛構人像參考圖庫

## 資料來源

- https://github.com/pengx17/live2d-forge
- https://github.com/pengx17/live2d-forge/releases
- https://live2d-forge.pages.dev
