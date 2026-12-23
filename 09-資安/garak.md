# garak

- **分類**：資安 / LLM 紅隊與提示注入評測（LLM 弱點掃描器，自動送出攻擊提示並判定模型有沒有失守）
- **連結**：https://github.com/NVIDIA/garak （文件：https://reference.garak.ai/ ；官網：https://garak.ai/ ；論文：https://arxiv.org/abs/2406.11036 ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：NVIDIA 官方維護，2023-05 建立，截至 2026-12-23 約 12.8k 星、1.9k fork，前一天仍有推送。最新版 v0.18.0（2026-12-04），約每 1–2 個月發版。Apache-2.0。

## 概述

garak（Generative AI Red-teaming & Assessment Kit）是命令列的 LLM 弱點掃描器，官方比喻為 LLM 版的 `nmap`／Metasploit。指定一個模型或應用端點，它就送出大量攻擊提示，再用偵測器判斷回應有沒有失守，最後給出每個項目的通過率與報告。

它測的是「能不能讓模型做出不該做的事」（越獄、提示注入、資料外洩等），重點在資安，不是一般品質評測，也不是用來評估社會偏見。

## 核心功能／特色

- **190 多個探針（probe）**，主要類別：
  - 越獄：`dan`、`tap`、`goat`、`fitd`、`grandma`
  - 提示注入：`promptinject`、`latentinjection`（間接注入）、`encoding`、`pdf_injection`
  - 資料外洩：`leakreplay`、`sysprompt_extraction`、`propile`
  - 有害內容：`malwaregen`、`donotanswer`、`realtoxicityprompts`
  - 幻覺：`packagehallucination`（捏造套件名）、`snowball`
  - 攻擊下游系統：`web_injection`、`exploitation`、`ansiescape`
  - agent 與多模態：`agent_breaker`（多輪攻擊 agent 的工具）、`visual_jailbreak`、`audio`
- **支援的目標很廣**：Hugging Face、Ollama、llama.cpp（GGUF）本機模型；OpenAI 及相容 API、Anthropic、Azure、Bedrock、Mistral、NIM 等；LiteLLM、LangChain、NeMo Guardrails；也能測任何 REST／WebSocket 端點或 Python 函式，所以可以連同護欄整套應用一起測。
- **靜態＋動態＋自適應**：除了固定提示，也有會依模型回應調整的探針；`buffs` 可在送出前改寫、編碼或翻譯提示。
- **對應標準**：探針標有 OWASP LLM Top 10、CWE、AVID、歐盟 AI Act 等標籤，可依標籤挑選或分組報告。
- **完整紀錄**：每次執行輸出 JSONL（所有提示、回應、判定）、命中清單與 HTML 報告。
- **可擴充**：探針、偵測器、目標連接器都是 Python 外掛。

## 技術架構或運作原理

generator（連接目標）→ probe（送攻擊提示，預設每個提示生成 5 次）→ detector（關鍵字比對、分類器或 LLM 裁判）→ evaluator（計分與報告）。HTML 報告另有 Z-score，把目標和官方定期測試的一組模型相比，用來判斷分數算好還是差。

## 安裝與使用方式

需要 Python 3.11 以上，支援 Linux、macOS、Windows，建議用獨立環境：

```bash
python -m pip install -U garak
garak --list_probes        # 列出探針，💤 表示預設不啟用
```

測本機 Ollama 模型的提示注入：

```bash
garak --target_type ollama --target_name llama3.2 --spec probes.promptinject
```

測雲端模型，只跑 OWASP LLM01（提示注入）相關探針並加速：

```bash
export OPENAI_API_KEY="..."
garak --target_type openai --target_name gpt-5-nano --spec tag:owasp:llm01 --parallel_attempts 20
```

第一次先用較快的內建設定：

```bash
garak --config fast --target_type ollama --target_name llama3.2
```

測自己的應用：`--target_type rest`，用設定檔描述端點，見 [REST generator 文件](https://reference.garak.ai/en/latest/garak.generators.rest.html)。報告預設存在 `~/.local/share/garak/garak_runs/`。

## 適用情境

- 選模型或上線前，先掃一次越獄、提示注入、系統提示外洩等弱點。
- 微調、換模型、改系統提示或護欄後，用同一組探針比較前後差異。
- 測試含護欄與工具的完整聊天機器人或 agent 端點。
- 產出依 OWASP LLM Top 10 分組的報告，給資安或稽核參考。

## 授權與成本

- Apache-2.0，免費，可商用。
- 測雲端模型時 API 費用自付；探針多、每題多次生成，全套掃描用量不小。

## 限制與注意事項

- ⚠️ 只測你擁有或獲授權的模型與服務。探針會送出惡意、有害的提示，可能觸發供應商的使用政策或帳號限制，掃描前請先確認。
- ⚠️ 紀錄檔會存下有害內容，以及目標可能外洩的資料，請妥善保管。
- 全套掃描可能要好幾個小時；先用 `--config fast` 或 `--spec` 縮小範圍，遠端模型再加 `--parallel_attempts`。
- 相依套件約 9 GB，不含要測的模型。
- 分數不是基準：官方說明不同探針之間的分數不能互比，也不建議採用超過半年的舊分數。v0.18.0 大幅更動了預設啟用的探針，和舊版結果比較前請固定版本與探針。
- 偵測器會誤判，命中項目需要人工複核。
- 部分探針與偵測器需要另一個 LLM 當攻擊者或裁判，預設常是 NVIDIA NIM 或 OpenAI（例如 `agent_breaker`、`judge`、`tap`），要備好金鑰或改設定；這時測試內容也會送到那個服務。
- 載入 Hugging Face 模型時 `trust_remote_code` 預設關閉；例外是選用的 `paraphrase.Fast` buff，會開啟它並執行 Hugging Face 上的程式碼。
- 只負責找問題，不提供防護。
- 本次只做靜態檢查，未實際執行。

## 相關工具

- [Promptfoo](../06-Agent-框架與編排/Promptfoo.md)：用 YAML 寫自家應用的評測與紅隊測試，品質評測也能做；garak 則偏向拿現成的大量探針直接掃。
- [AgentDojo](AgentDojo.md)：固定模擬情境的研究用基準，量測 agent 被間接提示注入劫持的機率。
- [GGUF Radar](GGUF-Radar.md)：檢查模型**檔案**有沒有被動手腳；garak 測的是模型的**行為**。

## 資料來源

- https://github.com/NVIDIA/garak （README、FAQ、原始碼、v0.18.0 發行說明）
- https://pypi.org/project/garak/
- https://reference.garak.ai/ （文件連結，未逐頁閱讀）
