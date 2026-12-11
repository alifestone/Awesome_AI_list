# ⚙️ 推論與訓練引擎

在自己的電腦上執行與微調模型的軟體，以及讓本地推論更穩的修正檔（如 Qwen chat template）。

### [Strata](Strata.md)

開源本地推論引擎，目標是讓通常要伺服器才能跑的大型 MoE 模型 Qwen3.8-Flash-Next，在一般遊戲 PC（NVIDIA 或 AMD 顯卡）上執行。做法是把專家權重分層放在 VRAM、RAM 與 SSD。MIT。

可以做到：
- 用 12 GB 以上顯卡 + 32～64 GB RAM 在本機跑 Qwen3.8-Flash-Next，資料不上雲。
- 聊天、程式碼生成、讀圖。
- 提供本地 OpenAI／Anthropic 相容 API，當 Claude Code 等 coding agent 的後端模型。

### [Strata Easy TW](Strata-Easy-TW.md)

Strata 的非官方繁體中文 Windows 安裝導覽器：左邊跑官方安裝腳本，右邊用中文解釋每一步，可另選 SC117 的第三方低拒答模型。MIT。⚠️ 2026-10 剛發布的 pre-release，完整安裝與推論流程尚未端到端驗證。

可以做到：
- 不熟命令列也能用圖形介面在 Windows 安裝 Strata，看中文說明回答安裝問題。
- 先用離線展示熟悉流程，不下載任何模型。
- 實驗性地改用 SC117 的 abliterated GGUF 模型。

### [Unsloth](Unsloth.md)

開源的 LLM 執行與訓練框架，主打微調更快、更省顯存。除了 Python 函式庫，也有本地 UI／桌面 App，可執行 GGUF、MLX、擴散、embedding、語音等模型。

可以做到：
- 在單張 GPU 上用 LoRA／QLoRA 微調 Llama、Qwen、Gemma、gpt-oss 等開源模型。
- 做 GRPO、DPO 等偏好或強化學習訓練。
- 微調後匯出 GGUF 給 llama.cpp、Ollama 使用。
- 不寫程式，用圖形介面走完「資料集 → 訓練 → 執行 → 匯出」。
- 用本地模型驅動 Claude Code、Codex。

### [LlamaFactory](LlamaFactory.md)

開源的 LLM／VLM 微調框架，支援 100+ 種模型，用 YAML 設定或 LLaMA Board 網頁介面就能微調，不必寫訓練程式。涵蓋 LoRA、QLoRA、全參數微調與 PPO／DPO／KTO／ORPO 等後訓練。Apache-2.0。

可以做到：
- 在瀏覽器裡選模型、資料集、超參數，用 4-bit QLoRA 在約 6 GB 顯存上微調 7B 模型（官方估計）。
- 走完 SFT → 獎勵模型 → PPO／DPO 的完整後訓練流程。
- 微調圖像、影片、音訊理解等多模態模型。
- 訓練完在同一介面對話測試、合併匯出，或用 vLLM／SGLang 開 OpenAI 相容 API。
- 支援 NVIDIA、AMD 與華為昇騰 NPU。

### [Janas](Janas.md)

純 C 寫成的本地 MoE 推論引擎，權重留在 SSD、需要的專家再串流進記憶體，可跑比 RAM 還大的模型（如 Qwen3-Next-80B）；可搭配 Vulkan GPU 與 Intel Core Ultra 的 NPU 加速讀提示。GPL-3.0+。實驗性質。

可以做到：
- 在 32 GB 筆電上跑 48 GB 的 80B MoE 模型。
- 提供 OpenAI 相容 API、MCP 與程式碼補全給編輯器、Claude Code。
- 在 Intel Core Ultra 筆電上用 NPU 加快小模型讀長提示（Linux，實驗性）。
- 用 `janas-bench` 量測自己的機器。

### [DeepInfer](DeepInfer.md)

DeepSeek 官方開源的推論框架，就是 DeepSeek 自家大規模線上服務背後的引擎。目前只支援 DeepSeek-V4.1-Flash，硬體限 NVIDIA SM100（Blackwell）與華為昇騰 950。Apache-2.0。⚠️ 開源版只有離線推論，未含 KV cache 系統與 prefill／decode 分離部署。

可以做到：
- 在 Blackwell／昇騰 950 叢集上跑 DeepSeek-V4.1-Flash 離線推論。
- 用 MoE 專家平行（EP + EPLB）、DSpark 推測解碼加速大規模推論。
- 開啟 batch-invariant 推論與決定性取樣，讓輸出可重現。
- 用 regex、JSON schema 或 EBNF 限制輸出格式。

### [Project Maya](Project-Maya.md)

從 Strata 引擎改寫的本地推論引擎，專為 GLM-5.3-Flash（321B MoE）與 DeepSeek-V4.1-Flash-1017（748B MoE）打造：專家分層放在 VRAM／RAM／NVMe SSD，一張到 16 張 GPU 都能跑。MIT。⚠️ AMD 與 Windows 為實驗性；執行時會佔住幾乎所有空閒 RAM。

可以做到：
- 用一張 24 GB 顯卡 + 32 GB 以上 RAM 在本機跑 GLM-5.3-Flash，資料不上雲。
- 提供 OpenAI／Anthropic 相容 API，當 Claude Code 等 coding agent 的後端，最多 8 個請求平行。
- 用 KV streaming 在單張 RTX 3090 上開到 1M context。
- 用 `--calibrate` 依自己的硬體自動調校。

### [TurboFieldfare](TurboFieldfare.md)

以 Swift＋Metal 自寫、只跑 Gemma 4 26B-A4B 的推論引擎：記憶體只放約 2 GB 的共用核心與 KV cache，專家每個 token 從 SSD 串流，8 GB 的 Apple Silicon Mac 也能跑。Apache-2.0。⚠️ 需 macOS 26；本機伺服器無驗證，只能留在 loopback。

可以做到：
- 在 8 GB 的 MacBook Air 上離線跑 Gemma 4 26B-A4B（作者實測約 5–6 tok/s，M5 Pro 約 31–35）。
- 用原生 Mac app 聊天，或另裝 vision pack 讀圖（M2 以上）。
- 開本機 OpenAI 相容 API（串流、function tools）接 OpenCode 等工具。

### [edge0](edge0.md)

開源的串流 MoE 推論框架：專家權重從 SSD 按需串流，搭配訓練過的 prerouter 提前一步預測要載入哪些專家，以及補回 4-bit 量化損失的 Recover-LoRA。附兩個調校好的模型（Edge0-35B-A3B、Edge0-8B-A1B），另有 macOS、iOS、Android、Windows 原生引擎。Apache-2.0。⚠️ Python 版目前只支援 Apple Silicon；「35B 約 2.5–2.9 GB」是 MLX allocator 峰值，不是程序實際佔用。

可以做到：
- 在 24 GB 的 Mac mini 上跑 35B MoE（作者實測 decode 約 15–18 tok/s），開 OpenAI 相容 API。
- 在 iPhone、Android 手機或 Windows PC 上離線跑 8B／35B MoE。
- 研究 SSD 專家卸載與路由預測（附技術報告）。

### [QwenGyre](QwenGyre.md)

阿里巴巴提出的強化學習訓練框架（論文），專門訓練單次要跑好幾小時、用掉近百萬 token 的超長任務 agent：GPU 在 rollout 與訓練之間彈性切換而不中斷執行中的 agent，並把分支軌跡整理成共享前綴的樹、去重後再訓練。⚠️ 目前只有論文，未公開程式碼；實驗規模為資料中心等級。

可以做到（依論文）：
- 訓練 Qwen 3.8 2.4T 等級模型時，比 Colocate 快最多 1.85×、比 Async 快最多 1.78×。
- 48 步內把 NL2RepoBench 通過率從 52.5% 提升到 58.5%。
- 對逾時的執行打部分分數，不浪費已完成的工作。

### [dLLM](dLLM.md)

擴散語言模型（一次並行去遮罩多個 token，而非逐字自迴歸生成）的訓練、推論與評測函式庫，建立在 `transformers` Trainer 與 `lm-evaluation-harness` 上，附 LLaDA、Dream 的範例與 MDLM、BD3LM、Edit Flows 等演算法實作。Apache-2.0。

可以做到：
- 預訓練、微調、評測 LLaDA 與 Dream，支援 LoRA、4-bit、DeepSpeed、FSDP。
- 把任意自迴歸模型或 BERT 微調成擴散模型（官方釋出 0.5B／0.6B 的 Tiny-A2D 與 BERT-Chat）。
- 用 Fast-dLLM 加速推論，或用 diffu-GRPO 做強化學習。

### [colibri](colibri.md)

純 C 寫成的分層 MoE 推論引擎：熱門專家放 GPU（CUDA、Vulkan、Metal），溫的放 RAM，冷的從 NVMe 串流，一套引擎從 8 GB 筆電到多 GPU 主機都能跑；13 個引擎涵蓋 GLM-5.2、Kimi K3（2.8T）、DeepSeek V4／V4.1 Flash、Qwen3.6／3.8 等，也能直接讀 GGUF。一步安裝腳本會依機器推薦模型。Apache-2.0。⚠️ 大模型速度由硬碟決定，筆電上可能每秒不到 1 token。

可以做到：
- 在沒有大顯卡的電腦上，用 SSD 串流跑數千億到兆級參數的 MoE 模型，資料不上雲。
- 提供 OpenAI／Anthropic 相容 API（工具呼叫、讀圖、出圖），當 Claude Code 等 coding agent 的本地後端。
- 用 System One API 對封閉式問題回傳帶機率的決策（與 Jev API 相容）。
- 在儀表板即時看每個專家何時被觸發、每輪時間花在哪。

### [Betelgeuse](Betelgeuse.md)

llama.cpp 的 C++／CUDA fork，把 MoE 路由專家按需從 NVMe 分頁進有上限的 VRAM 池，目標是用 RTX 3060 12 GB + 16 GB RAM 跑 DeepSeek-V4.1-Flash（748B）與 Qwen3.8 Flash Next（自測熱跑約 19／22 tok/s）。附 OpenAI 相容的 `bel-server`。MIT。⚠️ 實驗性：只認證 `sm_86`＋Linux＋本機 NVMe，一個程序只能一個 context、記錄的 context 只有 512。

可以做到：
- 用 12 GB 顯卡、16 GB RAM 在本機跑 748B 的 DeepSeek-V4.1-Flash，資料不上雲。
- 以 `bel-server` 提供 OpenAI 相容 API，或用 `bel-cli` 互動聊天。
- 研究 VRAM 熱池、`io_uring` 專家串流與 Engram 表暫存的實作。

### [OpenVINO](OpenVINO.md)

Intel 官方開源推論工具組：把 PyTorch、TensorFlow、ONNX 等模型轉成 OpenVINO 格式，針對 CPU（x86、ARM）、Intel 內顯／獨顯與 Core Ultra NPU 最佳化後執行；涵蓋視覺、語音、LLM、VLM、文生圖，另有 GenAI 函式庫、NNCF 壓縮與 Model Server。C++／Python／C／Node.js API。Apache-2.0。⚠️ 模型轉換工具 `ovc` 預設送匿名使用統計到 Google Analytics，用 `opt_in_out --opt_out` 關閉。

可以做到：
- 沒有 NVIDIA GPU，用 Intel 筆電的內顯或 NPU 本機跑 LLM、Whisper、YOLO。
- 把模型轉檔後部署到邊緣裝置，不必帶原本的訓練框架。
- 當 ONNX Runtime、vLLM、`torch.compile`、Hugging Face Optimum 的 Intel 加速後端。

### [Qwen Fixed Chat Templates](Qwen-Fixed-Chat-Templates.md)

不是模型，而是可直接替換的 Qwen 3.5／3.6／3.8 Jinja chat template，修正官方模板的渲染錯誤、KV cache 失效、空白 `<think>` 污染、agent 卡死等問題。

可以做到：
- 在 llama.cpp、LM Studio、vLLM、SGLang、MLX 等本地引擎上穩定跑 Qwen。
- 讓 Qwen 接 Claude Code、Cline、Cursor 等 agent 或工具呼叫流程時不再崩潰或卡住。

### [Magnitude](Magnitude.md)

開源本地推論引擎（Rust），把 MoE 模型分層放在 GPU、RAM 與 SSD，並在你的晶片上自動調校 kernel、搭配推測解碼 drafter；支援 Apple Silicon（Metal）、NVIDIA（CUDA）、AMD／Intel（Vulkan）或純 CPU，附桌面 App、CLI 與 Docker。Apache-2.0。⚠️ 多 GPU 機器上一個模型只用一張卡。

可以做到：
- 在 Mac 或一般 PC 上跑超過 VRAM 的 DeepSeek V4.1、Qwen、GLM、Gemma 4 等 GGUF 模型，不用自己調參。
- 一鍵接上 Claude Code、Codex、OpenCode、Cline 等 agent，其他工具走 OpenAI 相容 API。
- 直接讀取 LM Studio、Ollama、llama.cpp 已下載的 GGUF。

### [Basalt](Basalt.md)

只為 NVIDIA Blackwell（RTX 50 系列、DGX Spark 等）打造的本地推論引擎，fork 自 Strata：放不進 VRAM 的 MoE 專家留在系統 RAM，也可分到多張 GPU；支援 Qwen3.8-Flash-Next、DeepSeek-V4.1-Flash、Qwen4-35B-A3B、Gemma 4、GLM-5.3-Flash 等 10 個模型家族，附 OpenAI／Anthropic 相容 API 與網頁介面。MIT。⚠️ 主卡必須是 Blackwell；只讀 `.basalt` 格式；預編譯 Linux 版不支援 Ubuntu 22.04。

可以做到：
- 用 RTX 5090 等 Blackwell 卡在本機跑 DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next 等大型 MoE。
- 用 NVFP4、STQ-Trellis 等量化 pack 搭配預設開啟的推測解碼加速。
- 讀 PDF、圖片，部分 Qwen 模型可讀影片；給 Claude Code 等 agent 當本地後端。

## 怎麼挑

- **想在家用 PC 跑大型 MoE 模型**：Strata；想要繁中圖形介面帶著裝，可試 Strata Easy TW（測試版）。
- **想用 SSD 串流跑超過 RAM 的 MoE 模型（實驗性）**：Janas。
- **想要裝好就能用的桌面 App，自動推薦模型、一鍵接 agent，Mac／NVIDIA／AMD／Intel／純 CPU 都行**：Magnitude。
- **想用一套引擎跑很多種前沿 MoE 模型（GLM、Kimi、DeepSeek、Qwen），有沒有 GPU 都行**：colibri。
- **想微調模型，或要一個圖形介面跑本地模型**：Unsloth。
- **想用網頁介面微調 100+ 種模型，或需要 PPO／DPO 等完整後訓練流程**：LlamaFactory。
- **想在自己的 GPU 上跑 GLM-5.3-Flash 或 DeepSeek-V4.1-Flash**：Project Maya。
- **有 RTX 50 系列等 Blackwell 顯卡，想榨出最多速度跑多種 MoE 模型**：Basalt。
- **只有一台記憶體不大的 Mac，想跑 Gemma 4 26B-A4B**：TurboFieldfare。
- **想在 Mac、手機或 Windows 上跑 35B MoE，模型與調校一起包好**：edge0。
- **有資料中心 GPU／NPU 叢集，要自架 DeepSeek-V4.1-Flash**：DeepInfer。
- **想了解超長任務 agent 的大規模 RL 訓練怎麼做（研究參考）**：QwenGyre（只有論文）。
- **想訓練或研究擴散語言模型（LLaDA、Dream 等）**：dLLM。
- **只有 RTX 3060 12 GB、16 GB RAM，想跑 DeepSeek-V4.1-Flash 或 Qwen3.8 Flash Next（實驗性，限 Linux）**：Betelgeuse。
- **手上是 Intel CPU／內顯／Arc／Core Ultra NPU，想讓模型跑更快或部署到邊緣裝置**：OpenVINO。
- **本地跑 Qwen 一直出問題（渲染錯誤、KV cache 失效、agent 卡住）**：先換 Qwen Fixed Chat Templates。
- 可以跑哪些模型，見 [模型](../10-模型/)。
