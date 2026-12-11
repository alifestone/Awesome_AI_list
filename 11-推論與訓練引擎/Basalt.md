# Basalt

- **分類**：推論與訓練引擎
- **連結**：https://github.com/jesdga95/basalt
- **官網**：https://basalt.jgulfo.com

## 原清單說明

只為 NVIDIA Blackwell（RTX 50 系列等）打造的本地 LLM 推論引擎：放不進 VRAM 的 MoE 專家留在系統 RAM，也可分到多張 GPU；支援 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等 10 個模型家族，附 OpenAI／Anthropic 相容 API 與網頁介面。MIT。

## 概述

Basalt 是 jesdga95 維護的開源推論引擎，fork 自 [Strata](Strata.md)，並改寫自 Infernix、ggml／llama.cpp、NInfer 的 kernel（repo 建立於 2026-10-06，2026-12-11 時約 5.7k 星、1.0k fork，最新版 v0.7.2 於 2026-12-09 發布）。和 Strata 只跑 Qwen3.8-Flash-Next 不同，Basalt 只認 Blackwell 架構（sm_120／sm_121），換來 NVFP4 等新精度與針對該架構調過的 kernel，並支援多個模型家族。

伺服器在 `127.0.0.1` 提供 OpenAI 與 Anthropic 相容 API，同一個連接埠也有網頁介面，可聊天並即時看速度與請求狀態。模型使用 Basalt 專屬的單一 `.basalt` 檔，作者在 Hugging Face `jesdga` 帳號下發布打包好的版本。

## 核心功能／特色

- **MoE 專家放 RAM**：放不進 VRAM 的部分（MoE 模型的專家）留在系統 RAM，也可再分到其他 GPU；多卡怎麼分依模型而定（`--gpu-mode split`／`peer` 等，部分模型只能單卡）。
- **支援的模型**（依 README 表格）：

  | 模型 | Context | Drafter | 讀圖 |
  |---|---|---|---|
  | Qwen3.8-Flash-Next | 262K（YaRN 可更長） | MTP | ✓ |
  | DeepSeek-V4.1-Flash | 1M | DSpark | ✓ |
  | Qwen3.8-27B | 262K | DFlash 2 | ✓ |
  | Qwen4-35B-A3B | 1M | DFlash 2、MTP | ✓ |
  | Qwen3.6-35B-A3B | 262K | MTP | ✓ |
  | Hy4-flash（騰訊） | 1M | DFly2 | ✓ |
  | Inkling 2 Mini | 1M | DSpark | ✓ |
  | ERNIE-5.5-Flash | 1M | DSpark | ✗ |
  | Gemma 4 | 262K | assistant drafter | 26B A4B、31B |
  | GLM-5.3-Flash | 依 pack | next-n（預設關） | ✗ |

- **推測解碼預設開啟**：每個模型都有 drafter，除非上表註明，預設啟用。
- **STQ-Trellis（`v8`）pack**：每個專家混合位元率的 trellis 量化（1.50～4.00 bpw），縮小 VRAM／RAM 用量；目前支援 DeepSeek-V4.1-Flash（單卡與雙卡 split）與 Qwen4-35B-A3B（單卡）。
- **文件、圖片、影片**：所有模型都讀 PDF 與文字；讀圖需 `--vision`；Qwen4-35B-A3B、Qwen3.8-Flash-Next、Qwen3.8-27B 可讀影片（需 FFmpeg，Flash-Next 用 NVDEC 在 GPU 解碼）。
- **工具呼叫與 JSON schema 在解碼時用文法強制**（依官網與 aiposthub 報導）。
- **附帶工具**：`basalt-bench`（測速）、`basalt-probe`（診斷）、`basalt-vision`。

## 技術架構或運作原理

- 主要以 C++／CUDA 撰寫，CMake＋Ninja 建置；Python 用於工具腳本。
- 只支援 Blackwell：桌機與專業卡為 compute capability 12.0（sm_120），DGX Spark／GB10 與 RTX Spark 筆電的整合 Blackwell 為 12.1（sm_121）。
- 建置時以 `-DBASALT_MODELS=` 選要編進去的模型（`all` 或個別 id），只編需要的模型可縮短編譯時間。
- 官網提到 RTX 40 系列只能當第二張卡，且需從原始碼建置並加 `-DPEER_ADA=ON`（README 未提）。

## 安裝與使用方式

需求：Linux x86-64（AVX2）或 Windows 10 1903+ x64＋Blackwell 顯卡；或 DGX Spark（Linux Arm64）、RTX Spark 筆電（Windows on Arm，CUDA 13.4+）。CUDA 13、CMake 3.24+、Ninja、GCC 13+（Linux）、Python 3.12+，以及足夠放專家的系統 RAM。

預編譯版：[Releases](https://github.com/jesdga95/basalt/releases) 有 Linux／Windows 的 x64 與 Arm64 壓縮檔（不含 CUDA 與 Python；Windows 需把 CUDA 13 runtime 與 cuBLAS 放進 `PATH`）。

從原始碼建置：

```sh
git clone https://github.com/jesdga95/basalt && cd basalt
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBASALT_MODELS=all
cmake --build build
pip install -r requirements.txt
```

下載模型（以 Qwen4 NVFP4 為例）並啟動：

```sh
hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
bin/basalt serve --config basalt_config.json
```

`basalt_config.json` 範例：

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen4-35B-A3B-NVFP4.basalt", "alias": "qwen4", "gpu": 0, "kv": "int8", "max-context": 8192 }],
  "server": { "port": 8080 }
}
```

console 出現 `loaded` 即可使用；健康檢查在 `http://127.0.0.1:8080/health`，OpenAI 相容端點為 `/v1/chat/completions`。

## 適用情境

- 手上有 RTX 5090／5080 等 Blackwell 顯卡，想在本機跑 DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next 等放不進 VRAM 的大型 MoE。
- 想用 NVFP4 等 Blackwell 原生精度跑 Qwen4-35B-A3B、Gemma 4 等中型模型，並要推測解碼加速。
- 需要本地 OpenAI／Anthropic 相容 API 給 Claude Code 等 coding agent 當後端。
- DGX Spark 或 RTX Spark 筆電使用者。

## 授權與成本

- **MIT**；第三方程式碼授權見 `THIRD_PARTY_LICENSES`，模型權重依各自 model card 授權。
- 軟體免費，在自己的硬體上執行。

## 限制與注意事項

- **一定要有 Blackwell**：主卡必須是 RTX 50 系列或其他 Blackwell；RTX 40 以下不能單獨使用。
- 預編譯的 Linux 版需 glibc 2.38 與 `GLIBCXX_3.4.32`，**Ubuntu 22.04 跑不了**，要自己建置或用容器映像。
- 只讀 `.basalt` 格式，不能直接載入任意 GGUF；GLM-5.3-Flash 需自己從 Unsloth 的 GGUF 轉檔。
- v0.7.2 起 `--max-running` 預設為 1，要同時處理多個請求需明確指定（aiposthub 報導）。
- aiposthub 報導另提到：需 R580 以上驅動；Linux 615 系列早於 615.71.09 的驅動可能無限重複輸出；Windows 沒有公開的品質量測與主要 benchmark，可能遇到 TdrDelay 逾時；WSL2 內若裝了 Linux 版 NVIDIA 驅動會當掉。
- 速度數據為官方在 RTX 5090（400 W、int8 KV）上自測，比較表也是專案自己做的；官網的社群跑分與心得來自 Hugging Face／GitHub 留言，未經獨立驗證。
- 官網與 README 有出入（官網建置指令漏了必要的 `-DBASALT_MODELS`、Python 版本寫 3.10+ 而 README 為 3.12+），以 README 與 `docs/platforms.md` 為準。
- 專案約兩個月大、發版頻繁，正式使用前建議固定版本。

## 相關工具

- [Strata](Strata.md)：Basalt fork 的上游，只跑 Qwen3.8-Flash-Next，支援 NVIDIA 與 AMD 一般顯卡。
- [Project Maya](Project-Maya.md)：同樣改寫自 Strata，專跑 GLM-5.3-Flash 與 DeepSeek-V4.1-Flash，可用 VRAM／RAM／SSD 三層與 1～16 張 GPU。
- [Magnitude](Magnitude.md)、[colibri](colibri.md)、[Betelgeuse](Betelgeuse.md)：不限 Blackwell、可讀 GGUF 的分層 MoE 引擎。
- [DeepInfer](DeepInfer.md)：DeepSeek 官方的資料中心級框架，需 SM100／昇騰 950。

## 資料來源

- https://github.com/jesdga95/basalt
- https://basalt.jgulfo.com
- https://www.aiposthub.com/basalt-rtx-50-blackwell-local-inference-moe-experts-ram-20261210/
