# Muse Glimmer 1.5

- **分類**：模型 / 本地可跑的通用 / 推理模型
- **連結**：https://huggingface.co/collections/meta-models/muse-glimmer-15 （主 repo：https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B ；Ollama：https://ollama.com/library/muse-glimmer-1.5 ；Unsloth GGUF：https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF ）

## 概述

Muse Glimmer 1.5 是 Meta Superintelligence Labs 在 2026 年 12 月發布的開放權重多模態模型（文字＋圖片＋影片 → 文字），Apache-2.0，定位是在自己的電腦上跑 coding 與 agent 工作。它是約 29.6B 參數的**稠密**模型（不是 MoE），架構與大小沿用 1.0 版，主要提升 agent、寫程式與長 context 能力。

官方同時釋出兩種經量化感知蒸餾（QAD）訓練的 4-bit 版本，約 16–17.4 GB，以 24 GB 顯卡或 32 GB Mac 為目標；CyberQ 實測 16 GB 顯卡也能勉強放進 Q4 版，但限制不少（見下方實測）。

## 模型規格

| 項目 | 內容 |
| --- | --- |
| 架構 | 稠密 Transformer，52 層；每 4 層為 3 層局部注意力（滑動視窗 2,048）＋1 層全域注意力 |
| 參數量 | 約 29.6B，含約 1.8B 的視覺編碼器（ViT-G/14） |
| KV heads | 2（GQA 16:1），長 context 的 KV cache 較小 |
| Context 長度 | 1M+ tokens |
| 輸入／輸出 | 文字＋圖片＋影片 → 文字；不支援音訊 |
| 推理強度 | `low`／`medium`／`high`／`xhigh`（預設） |
| 知識截止 | 2026-02-28 |
| 推測解碼 | 附 DFlash-2 drafter（約 2.8B，repo 名稱帶 `-assistant`；GGUF repo 已內含） |

## 版本怎麼選

| Repo（`meta-models/`） | 大小（模型＋drafter） | 用途 |
| --- | ---: | --- |
| `Muse-Glimmer-1.5-30B-GGUF` | 17.4＋1.9 GB（含視覺 mmproj） | llama.cpp；Mac、CPU、AMD／Intel、Blackwell 以前的 NVIDIA 顯卡 |
| `Muse-Glimmer-1.5-30B-NVFP4`（＋`-assistant`） | 17.4＋1.9 GB | SGLang／vLLM，NVIDIA Blackwell 顯卡 |
| `Muse-Glimmer-1.5-30B-ExecuTorch` | 依目標而異 | Meta 自家的 muse-inference 引擎 |
| `Muse-Glimmer-1.5-30B-INT4`（＋`-assistant`） | 16.0＋1.8 GB | 給引擎作者與轉檔者，一般引擎不能直接載入 |
| `Muse-Glimmer-1.5-30B`（＋`-assistant`） | 59.6＋5.5 GB | BF16 全精度，研究與微調 |

官方稱 4-bit 版的平均準確度損失為 NVFP4 1.3%、INT4 2.0%。

## 評測表現（Meta 模型卡）

標 AA 的項目為 Artificial Analysis 的評測；各模型皆為 xhigh（1.0 版為 high）。

| 評測 | Glimmer 1.5 | Glimmer 1.0 | Inkling 2 Mini | Qwen3.8-27B | Qwen4-35B-A3B |
| --- | ---: | ---: | ---: | ---: | ---: |
| AA Intelligence Index v5.0.2 | **34** | 6 | 20 | 20 | 25 |
| 每題輸出 tokens（AA，越低越省） | 66.2K | **26.1K** | 151.8K | 110.0K | 205.1K |
| DeepSWE v1.1 | **74.1** | 4.4 | 48.2 | 49.1 | 63.0 |
| Terminal-Bench 4.1（AA） | **34.9** | 0.5 | 5.6 | 5.6 | 21.2 |
| AutomationBench（AA） | **65.0** | 6.8 | 41.8 | 48.2 | 57.9 |
| OSWorld v2.1 | **32.1** | 1.9 | 10.0 | 22.4 | 17.2 |
| ScreenSpot Pro（原始） | 72.6 | 60.4 | **76.5** | 60.2 | 70.0 |
| VideoMME v2 | **66.0** | 52.3 | 56.6 | 61.1 | 62.8 |
| Omnilingual GAIA（非英文） | **73.0** | 62.4 | 59.0 | 61.3 | 63.9 |
| AA-Omniscience v1.1 | −5.9 | −32.0 | −9.0 | −6.0 | **2.0** |
| Siren AgentDojo 攻擊成功率 pass@5（越低越好） | **1.3** | 32.2 | 5.0 | 4.6 | 6.5 |

- 模型卡用的是較舊的 AA v5.0.2；據 CyberQ，現行 v5.1 為 Glimmer 1.5 **31**、Qwen4 24，仍是 40B 以下開放權重模型的第一。兩個版本的分數不能混著比。
- 事實知識偏弱：CyberQ 引用 AA-Omniscience 細項，與 1.0 相比幻覺率由 84% 降到 34%，但拒答率由 5% 升到 51%，答對率由 28% 降到 21%。

## 16 GB 顯卡實測（CyberQ，第三方）

環境為 RTX 5060 Ti 16 GB、Unsloth `UD-Q4_K_XL`（15.7 GB），除另註明外推理強度為 low；題數不多，當參考即可。

- **剛好塞滿**：32K context 全放 GPU 時用掉 15,843／16,311 MiB，生成約 26 tok/s。只放 36／52 層時掉到 5.7 tok/s。
- **比 MoE 慢**：同一張卡上 Qwen4-35B-A3B Q4_K_M 為 45.1 tok/s；但讀 prompt 是 Glimmer 較快（約 1,100 對 580–660 tok/s）。
- **繁體中文**：30 個樣本沒有出現簡體字，考題 20/20；Qwen4 有 12 個樣本混入簡體字，考題 15/20。
- **寫程式**（5 題各 2 次）：low 9/10、xhigh 10/10；Qwen4 為 low 7/10、high 10/10。
- **選工具**（20 題）：18/20，略輸 Qwen4 的 20/20。
- **長 context**：128K（KV cache 用 q8_0）找針測試 9/9。
- **圖片與影片**：視覺編碼器得放 CPU，一張圖約 30 秒，12 秒的影片要 196–382 秒。
- **Q2 量化＋DFlash-2**：平均約 71 tok/s，程式碼與 JSON 加速 3.2–3.6 倍，中文散文沒有加速（0.95 倍）；考題降到 17/20。

## 本地執行／使用方式

**Ollama（最簡單，下載約 19 GB；24 GB 顯卡或 32 GB Mac）**

```bash
ollama run muse-glimmer-1.5
```

**llama.cpp（官方 GGUF＋DFlash-2）**

```bash
hf download meta-models/Muse-Glimmer-1.5-30B-GGUF --local-dir Muse-Glimmer-1.5
cd Muse-Glimmer-1.5

llama-server \
  -m Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  --mmproj mmproj-Muse-Glimmer-1.5-30B-INT4.gguf --image-max-tokens 4096 \
  --model-draft dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf \
  --spec-type draft-dflash --spec-draft-n-max 15 -ngld 999 \
  -ngl 999 -fa on
```

- ⚠️ 官方上手指南（查證日 2026-12-23）寫明上游支援還在進行，圖片／影片與混合 KV cache 要看 llama.cpp PR [#35153](https://github.com/ggml-org/llama.cpp/pull/35153)、[#35154](https://github.com/ggml-org/llama.cpp/pull/35154) 是否已進到你的版本；SGLang、vLLM 也各有對應 PR。
- 影片輸入需要 `ffmpeg` 與 `ffprobe`。
- 16 GB 顯卡：改用 Unsloth `UD-Q4_K_XL`，把 context 限制在 32K 左右，不載入 drafter，並把視覺編碼器放 CPU（`--no-mmproj-offload`）或不載入。

**muse-inference（Meta 自家引擎，Apache-2.0，本機 HTTP 伺服器）**

```bash
uv pip install muse-inference
muse-inference pull glimmer_1_5
muse-inference serve
```

官方建議取樣：`temperature=1.0, top_p=0.95, top_k=64`；coding 與 agent 工作用 `high` 或 `xhigh`。

## 適用情境

- 有 24 GB 以上顯卡或 32 GB Mac，想離線跑 coding agent、終端機 agent 或電腦操作。
- 需要繁體中文輸出、又不想常混入簡體字的本機模型。
- 讀螢幕截圖、圖表、文件或短影片。
- 不適合：沒有搜尋工具輔助的事實問答；顯存不夠、必須把部分層放到 CPU 的電腦（改選 MoE 模型較快）。

## 授權與成本

- 授權：Apache-2.0，可商用；另附 [Usage Policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md)，禁止項目包括製作惡意程式、軍事用途、操作關鍵基礎設施、移除安全限制，並註明不供未滿 18 歲者使用。
- 成本：權重免費下載，不需申請。

## 限制與注意事項

- **資安檢查（2026-12-23）**：來源為 Meta 官方 `meta-models` 組織；主 repo 是 safetensors，沒有自訂 Python 程式碼，`config.json` 也沒有 `auto_map`（不需 `trust_remote_code`）。只檢查了檔案清單與設定，沒有下載權重掃描，也沒有審查 muse-inference 的程式碼。
- 接上工具時，官方建議對不可復原的操作加上人工確認；提示注入攻擊成功率雖低但不是零。
- 推理無法完全關閉，最低是 `low`；預設 `xhigh` 較慢，CyberQ 也觀察到它在簡短數學題上比 Qwen4 囉嗦。
- 稠密模型對顯存不足很敏感；CyberQ 提醒 Windows 會默默改用共享記憶體而不報錯，速度突然變慢時先查顯存。
- 1M context 是模型上限，實際可用長度取決於顯存與 KV cache 量化。
- 模型卡的評測由 Meta 整理發布，實測則是單一媒體的小樣本。

## 相關模型

- 同級比較對象：[Inkling 2 Mini](Inkling-2-Mini.md)（MoE）、Qwen4-35B-A3B（MoE）、Qwen3.8-27B（見 [Bonsai 2](Bonsai-2.md)）
- Muse Glimmer 1.0（前一代）

## 資料來源

- https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B （模型卡、GETTING_STARTED.md、USAGE_POLICY.md、檔案清單）
- https://huggingface.co/collections/meta-models/muse-glimmer-15
- https://ollama.com/library/muse-glimmer-1.5
- https://cyberq.tw/2026/12/20/meta-muse-glimmer-15-real-world-test/ （CyberQ 實測）
- https://www.ithome.com.tw/news/181496 （iThome 報導；使用者提供，查證時網站回應 403，內容未讀取、未引用）
