# Magnitude

- **分類**：推論與訓練引擎
- **連結**：https://github.com/magnitudedev/magnitude

## 原清單說明

開源本地推論引擎，把模型分散到 GPU、RAM 與 SSD，讓大型 MoE 模型在一般 Mac 與 PC 上執行；支援 Apple Silicon、NVIDIA、AMD、Intel 或純 CPU，一鍵接上常用的 coding agent。Apache-2.0。

## 概述

Magnitude 是 magnitudedev 團隊開發的開源推論引擎（repo 建立於 2026-06，2026-12 時約 1.05 萬星，幾乎每天發版，最新 `@magnitudedev/cli@0.3.19`）。提供桌面 App（macOS、Windows、Linux）、純 CLI（伺服器用）與 Docker 映像。它會先量測你的機器、推薦跑得動的模型，再自動調校 kernel 與記憶體配置，不需要手動下參數。主要用途是當 Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Cline 等 coding agent 的本地後端，其他工具則走 OpenAI 相容 API。

## 核心功能／特色

- **分層放模型**：GPU VRAM 放共用層與最常用的專家，系統 RAM 放次常用專家，其餘留在 NVMe SSD；每個 token 預測並提前把即將用到的專家從 SSD → RAM → VRAM 搬上來。
- **針對你的晶片調 kernel**：下載模型時在你的硬體上自動編譯、調校該模型的 kernel。
- **自動搭配推測解碼的 drafter**：推薦模型附帶 drafter，其他模型自動挑選，也可手動更換或關閉。
- **為多個 agent 同時使用設計**：KV 記憶體可伸縮、共用前綴快取；閒置時縮小 KV 記憶體以免拖慢電腦。
- **一鍵連接 agent**：在 App 的 Connections 或 `magnitude connections sync` 設定。
- **模型來源**：Hugging Face 上支援家族的任何 GGUF（含他人的量化與微調版），也能直接讀取 LM Studio、Ollama、llama.cpp、Hugging Face cache 已下載的 GGUF，不必複製。
- **支援的模型家族**（依 `inference/engine/families/` 目錄）：DeepSeek V4.1、Qwen（含 Qwen3.5、Qwen4 實驗版）、GLM-5 Next、Gemma 4、Llama、Nemotron-H、LFM2、Inkling 2 等。官網 magnitude.dev/models 列出推薦模型。

## 技術架構或運作原理

依 `inference/README.md` 與文件：

- **engine/**（Rust）：模型解讀、生成、排程、狀態管理與 headless CLI。
- **Seismic**：自家的數值編譯器與 runtime，負責在 CPU、Metal、CUDA、Vulkan 上執行與管理裝置資源。
- **service/**：HTTP API、模型清單、硬體評估、常駐管理與 worker 監控。
- 前端 CLI、桌面 App 與網站以 TypeScript（Bun）撰寫。
- 硬體後端：Apple Silicon 用 Metal；NVIDIA 用 CUDA（Ampere／RTX 30 以上，只需驅動，不用裝 CUDA toolkit）；AMD、Intel 等其他 GPU 用 Vulkan 1.1+（不使用 ROCm）；無 GPU 時跑 CPU。
- 完整上下文放不下時，自動改用放得下的最大 2 的冪次長度，但不低於 32K。

## 安裝與使用方式

桌面 App：從 https://magnitude.dev/download 下載（macOS Apple Silicon／Intel、Windows x64、Linux x64 的 .deb／.rpm／.pkg.tar.zst、Linux ARM64 的 .deb／.rpm）。

只裝 CLI（伺服器）：

```sh
curl -fsSL https://magnitude.dev/install.sh | sh     # macOS / Linux
irm https://magnitude.dev/install.ps1 | iex          # Windows PowerShell
```

常用指令：

```sh
magnitude hardware                  # 看偵測到的硬體
magnitude models recommend          # 依你的機器推薦模型
magnitude models search "QUERY"
magnitude models pull "owner/repo:QUANT"
magnitude models list
magnitude models load "MODEL_ID"
magnitude connections sync          # 重新同步已連接的 agent
```

- 模型預設存在 `~/.magnitude/models`（Windows 為 `%USERPROFILE%\.magnitude\models`），可在設定中改。
- 模型一小時沒有請求或系統記憶體不足時自動卸載。

## 適用情境

- 想在 Mac 或一般 PC 上跑超過 VRAM 的大型 MoE 模型（如 DeepSeek V4.1 Flash、Qwen 3.8 Flash Next）。
- 想要一個不用調參、裝好就能用的本地推論 App，並給 Claude Code、Codex、OpenCode 等 agent 當後端。
- 已用 LM Studio／Ollama 下載過 GGUF，想直接拿來跑。
- 手上是 AMD／Intel 顯卡或只有 CPU，又不想碰 ROCm。

## 授權與成本

- **Apache-2.0**；模型各有自己的授權。
- 軟體免費；README 稱模型下載後不需網路、沒有 token 費用，提示與檔案不會離開本機。

## 限制與注意事項

- 多張 GPU 的機器上，一個模型只會跑在一張 GPU（文件明載）。
- NVIDIA 需 Ampere（RTX 30）以上；較舊的卡要走 Vulkan 或 CPU。
- Mac 上的 Docker 碰不到 Apple GPU，只能跑 CPU，要 GPU 速度請用 macOS App。
- 專家從 RAM／SSD 串流比整個模型放進 GPU 慢；README 建議用 PCIe 5.0 等較快的 NVMe。
- 效能數據（magnitude.dev/benchmarks）為官方自測，未經獨立驗證。
- 專案非常新、發版頻繁，介面與指令可能變動。
- 安全檢查（2026-12-07，`--depth 1` clone 靜態掃描）：未見混淆程式、外傳憑證或可疑網址；`prepare` 腳本只產生版本檔並從 GitHub Releases 下載 ripgrep；安裝腳本只從 `github.com/magnitudedev/magnitude/releases` 下載並驗證 sha256 與簽章，Linux 伺服器安裝會要求 sudo 並註冊 systemd 服務；OpenTelemetry 只送到本機 `127.0.0.1`。這不是完整稽核，安裝前仍請自行判斷。

## 相關工具

- [Strata](Strata.md)、[Janas](Janas.md)、[colibri](colibri.md)、[Betelgeuse](Betelgeuse.md)、[edge0](edge0.md)：同樣把 MoE 專家分層到 VRAM／RAM／SSD 的本地引擎。Strata 只跑 Qwen3.8-Flash-Next；Magnitude 支援多個家族並附桌面 App。
- [Unsloth](Unsloth.md)：也有跑 GGUF 的本地 App，但重點在微調。
- llama.cpp、LM Studio、Ollama：Magnitude 可直接讀取它們下載的 GGUF。

## 資料來源

- https://github.com/magnitudedev/magnitude
- https://github.com/magnitudedev/magnitude/blob/main/docs/hardware.mdx
- https://github.com/magnitudedev/magnitude/blob/main/docs/models.mdx
- https://github.com/magnitudedev/magnitude/blob/main/inference/README.md
- https://docs.magnitude.dev
