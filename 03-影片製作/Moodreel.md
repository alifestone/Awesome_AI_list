# Moodreel

- **分類**：影片製作 / 程式化影片（量測參考影片的風格與節奏，再讓 coding agent 用程式碼畫出同風格的新片）
- **連結**：https://github.com/gnipbao/moodreel

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：作者 gnipbao。倉庫 2026-10-23 建立，v0.1.0（2026-10-24，pre-release，README 標為 pre-alpha）；截至 2026-11-29 約 260 星、35 fork，最近一次推送 2026-11-27，主分支持續有未發版的更新。核心 MIT；選用的 `kit/3dcv/` 為 CC BY-NC-SA 4.0。README 有英文與簡中版。

## 概述

口號是「Moodboard in, reel out」。給它一支參考影片（或一批圖），`measure` 會在本機量出配色、質感、字體與版面，影片還會量出時間點、緩動、錯開（stagger）與運鏡，寫成 `MEASURE.md`。接著由 coding agent（照附帶的 director skill）把這些量測寫成可重用的「風格包」：規則（`STYLE.md`）、每個數值的出處（`LEDGER.md`）、JavaScript 繪圖工具組與示範片。之後就能用這個風格畫**內容全新**的影片，每一幀都是程式碼畫的，不用影像／影片生成模型。

做完草稿後，`compare` 會排出跟參考差最多的段落，`diff` 告訴你某個剪接點早了或晚了幾幀，可以一個鏡頭一個鏡頭修。

## 核心功能／特色

- **量測而非目測**：從圖片讀配色、質感、字體、版面；從影片讀時間、緩動、錯開、運鏡與剪接。作者的理由是視覺模型能說出看到什麼，但抓不準時間
- **風格包**：每個數值都要在 `LEDGER.md` 註明是觀察、推算還是判斷；`moodreel pack --strict` 會拒絕找不到出處的數值
- **只取「文法」不取內容**：規則明確要求只學節奏、配色邏輯、動態與構圖，不複製參考片的角色、版面、logo、素材、音樂或字體
- **逐鏡比對**：`compare`（排出差異最大的時間窗）、`diff`（剪接點偏差幾幀）、`origin`／`dossier`（切鏡、推測每個鏡頭的做法、收集關鍵幀）
- **配樂與旁白**：`score.json` 定義段落與 cue，本機合成樂器輸出 WAV，可選下載 272 MB CC0 管弦樂取樣；`moodreel music` 把歌曲轉成節拍、鼓點、歌詞時間資料，讓畫面跟拍子走；macOS 上可放草稿旁白與字幕時間
- **交付檢查**：`film deliver` 渲染 MP4 與封面、混音到 −14 LUFS；`film check` 檢查黑幀、cue 時間、文字停留時間與素材版權標示
- **匯出**：可匯出到 [HyperFrames](./HyperFrames.md) 或 [Remotion](./Remotion.md)
- **內容庫**：59 份匯入的風格指南（來自 LemoLab，MIT），3 個用 Moodreel 蒸餾出的風格包（水墨、訊號版畫、ASCII 故障風發表片），以及多支附原始碼的範例片（瑞士風片頭、16-bit 像素 RPG、雙色印刷日出等）

## 技術架構或運作原理

- 三段流程：**量測參考**（Python CLI，影片處理靠 FFmpeg）→ **建立風格包**（agent 寫規則與出處，再用風格幀與示範片驗證工具組）→ **畫新場景**
- 每部片是一個 `window.render(t)`：只根據時間 `t` 畫出整幀，禁止 `Date.now()`、未設種子的亂數與跨幀狀態，所以可以任意跳到某一幀，渲染結果可重現
- 渲染器用 Puppeteer 的 Chrome 逐幀輸出再編碼；macOS 上有 FrameVelo 時會自動選用，要比較可重現性時加 `--engine chrome`
- director skill（`skills/moodreel/SKILL.md`）分「蒸餾」與「製作」兩種模式；蒸餾有三個人工確認點（規則寫好、風格幀、示範片）

## 安裝與使用方式

需要 Python 3.11+、uv、Node.js 22.18+ 與 npm，以及 FFmpeg（`ffmpeg`、`ffprobe` 要在 PATH）。第一次安裝會下載 Puppeteer 的 Chrome。範例不需 API key。

```sh
git clone https://github.com/gnipbao/moodreel.git
cd moodreel
uv sync --locked
npm ci

# 渲染內附範例，再拿它當參考量測
uv run moodreel render video examples/first-light --size 1280x720 --fps 24 --engine chrome --out out/first-light.mp4
uv run moodreel intake out/print-study out/first-light.mp4
uv run moodreel measure out/print-study
```

用內建風格開一部新片：

```sh
uv run moodreel styles swiss
uv run moodreel film new launch --style swiss-motion
# 寫 films/launch/TREATMENT.md 與 main.js 之後
uv run moodreel film deliver films/launch
uv run moodreel film check films/launch
```

搭配 coding agent 時，在 repo 裡開 agent，給類似這樣的指令：

> Read `skills/moodreel/SKILL.md` and use `uv run moodreel`. Make a 15-second title sequence for a night train in the Swiss Motion Graphics style. Show me a style frame before rendering the film.

## 適用情境

- 看到一支喜歡的動態設計或發表片，想學它的節奏與運鏡，做成自己產品的影片
- 把團隊的視覺風格整理成有數據根據、可重複使用的風格包
- 重製參考片時，想知道哪幾秒差最多、剪接點差幾幀，而不是憑感覺修
- 讓 agent 做片頭、發表片、歌詞 MV 這類可以完全用程式碼畫的影片

## 授權與成本

- **授權**：核心 MIT；匯入的風格指南保留 LemoLab 的 MIT 聲明。`kit/3dcv/`（移植自 3DCodeVerse）為 **CC BY-NC-SA 4.0**，新片預設不含，用 `--with 3dcv` 加入後該片只能非商用。
- **成本**：工具本身免費、本機執行；用 coding agent 製作時另有模型費用。

## 限制與注意事項

- pre-alpha，只有一個 pre-release 版本，CHANGELOG 顯示量測方式仍在改（例如 `compare` 改版後，舊分數與新分數不能直接比）
- 量測準度只在 12 支程式渲染、動態已知的測試片上評過（99 個目標屬性找到 95 個，另有 25 個誤報）；真實參考片的校準與人工評估還沒做
- 畫面完全靠程式碼畫，作者標註繪畫風、3D、像素、以音樂為主、真實材質等風格仍屬「之後才支援」的能力
- 旁白（`moodreel voice`）只支援 macOS
- 安裝需求多（Python、uv、Node、FFmpeg、Chrome）
- 重製別人的作品時，規則雖然只取風格不取內容，參考片本身的使用權仍要自己確認

## 相關工具

- [HyperFrames](./HyperFrames.md)、[Remotion](./Remotion.md)：Moodreel 可匯出到這兩個程式化影片框架
- [Cinetic](./Cinetic.md)、[onetake](./onetake.md)：同樣是讓 agent 導演動態影片的 skill，但不從參考片量測風格
- [Awesome Opus 5.5 Videos](./Awesome-Opus-5.5-Videos.md)：社群用程式碼做的動畫影片 prompt 清單，可當找參考片的來源

## 資料來源

- https://github.com/gnipbao/moodreel
- https://github.com/gnipbao/moodreel/blob/main/docs/workflows.md
- https://github.com/gnipbao/moodreel/blob/main/skills/moodreel/SKILL.md
- https://github.com/gnipbao/moodreel/blob/main/CHANGELOG.md
