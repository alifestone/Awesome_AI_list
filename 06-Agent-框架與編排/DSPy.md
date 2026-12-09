# DSPy

- **分類**：Agent 框架與編排 / 框架
- **連結**：https://github.com/stanfordnlp/dspy

## 原清單說明

用「寫程式」而非手調 prompt 來建構與最佳化 LLM 管線。

> 查證結果：與官方定位相符。官方口號為「Programming—not prompting—language models」，DSPy 全名為 **Declarative Self-improving Python**。

## 概述

DSPy 是源自 Stanford NLP 的 Python 框架（2022 年 12 月起公開開發），讓開發者用模組化的 Python 程式組合 AI 系統，並提供演算法自動最佳化其中的 prompt 與模型權重。無論是簡單分類器、複雜 RAG 管線或 agent 迴圈都適用。核心思想是：以結構化的「簽章（Signature）」描述任務，而不是手寫脆弱的 prompt，再以「最佳化器（Optimizer）」針對指標自動調整。

GitHub 數據（2026-12-09 透過 GitHub API 查得）：約 3.95 萬顆星、3.6 千 forks，主要語言 Python，最新 Release 為 **3.5.0**（2026-11-10，標題「A Lighter, Faster Foundation」；官網橫幅寫此版改進 PythonInterpreter、加速 GEPA、相容 MCP v2）。官網宣稱每月下載量 660 萬以上、貢獻者 484+、Discord 8.4 千人、60 多篇教學與範例；列出的使用者有 Databricks、Shopify、Dropbox、JetBlue、Replit、AWS、Nous Research（官網自述）。

### 3.5 版的主要變動（2026-11-10）

- **更輕的安裝**：LiteLLM 與 OpenAI 的 Python 套件改為選用，LM 呼叫改走內建的原生 `lm15` 引擎；官方量測預設安裝從 3.3.0 的 206.7 MiB 降到 30.9 MiB，相依套件從 65 個降到 25 個。
- **預設 Adapter 改為 `XMLAdapter`**：同一個 Signature 產生的實際 prompt 會跟舊版不同，升級後最好重新評估或重新最佳化。
- **`dspy.ReAct` 換成原本的 ReActV2**（以結構化歷史記錄工具迴圈），`ReActV2` 這個名稱保留到 3.6 前並標示棄用；3.4 起支援非同步 `await agent.acall(...)`。
- **`dspy.RLM`、`dspy.Flex`、`dspy.GEPA` 轉正**，不再是實驗功能。RLM 可裁切圖片、送出圖文混合子查詢，並能儲存與重載對話歷史；工具可以回傳圖片與檔案。
- **API 自動路由**：`model_type="auto"` 成為預設。
- **移除** `CodeAct` 與 `ProgramOfThought`（3.3.1 起已棄用），`TwoStepAdapter` 標示棄用；磁碟快取預設改為限制載入。
- 升級說明：https://dspy.ai/current/community/upgrading-to-3-5/

前一版 3.4.x（2026-09～10）重點：GEPA 預設改用 `InstructionProposer`、RLM 可建立 DSPy 子 agent、支援 Python 3.15、新增實驗性最佳化器 ReAnchor 與 Jev 整合型別（`Noul`、`Choice`、`Score`），以及 `dspy.LocalInterpreter`（官方註明只能跑可信任的程式碼，不是沙箱）。

## 核心功能／特色

- **Signatures（簽章）**：以型別化的輸入／輸出欄位宣告任務（`dspy.InputField`、`dspy.OutputField`，可用 `Literal`、`Optional`、`list[...]` 等型別），也可用字串簡寫如 `"question -> answer"`。
- **Modules（模組）**：決定簽章如何執行，介面相同、策略不同：`Predict`、`ChainOfThought`、`ReAct`（工具 + 推理迴圈，3.5 起即原本的 ReActV2）、`BestOfN`、`Refine`、`MultiChainComparison`、`Parallel`、`RLM`（用程式探索超長 context）、`Flex`（可最佳化的模組程式碼）等；`ProgramOfThought`、`CodeAct` 已在 3.5 移除；可繼承 `dspy.Module` 以一般 Python 控制流程組合。
- **Optimizers（最佳化器）**：給定範例與評分函式，自動調整 prompt（指令與示範）或權重：`GEPA`、`MIPROv2`、`BootstrapFewShot`、`BootstrapFewShotWithRandomSearch`、`BootstrapFinetune`、`BetterTogether`、`COPRO`、`SIMBA`、`KNNFewShot`、`LabeledFewShot`、`Ensemble`、`InferRules` 等；另有實驗性的 ReAnchor 與 RL 最佳化。
- **Adapters**：把簽章轉為實際 prompt 的轉換層（`XMLAdapter`〔3.5 起預設〕、`ChatAdapter`、`JSONAdapter`；`TwoStepAdapter` 已棄用）。
- **多模態**：`dspy.Image`、`Audio` 可作為簽章欄位型別。
- **工具與 MCP**：Python 函式可直接當工具傳給 ReAct；支援 MCP；內建 `PythonInterpreter`、`ColBERTv2` 檢索等。
- **評估**：`Evaluate`、`SemanticF1`、`answer_exact_match` 等。
- **工程功能**：快取、串流、非同步、儲存／載入、可觀測性與除錯。

## 技術架構或運作原理

1. 以 `dspy.LM("供應商/模型")` 設定語言模型（例：`dspy.LM("openai/gpt-5.4-nano")`）。
2. 定義 Signature 描述任務的輸入輸出。
3. 選擇 Module 執行（直接預測、思維鏈、ReAct 工具迴圈等），或組合多個模組成程式。
4. Adapter 把簽章與輸入格式化成 prompt，並解析模型輸出為 `Prediction`。
5. 提供訓練集與 metric，呼叫 optimizer 的 `compile()`，自動搜尋更好的指令、few-shot 示範，或進行微調；結果可 `save()` 成 JSON 重用。

官網範例：以 `dspy.GEPA(metric=semantic_f1, auto="medium")` 最佳化 RAG，F1 從 0.41 提升到 0.63（官網示範數據）。

相關論文：Demonstrate-Search-Predict（2022-12）、DSPy: Compiling Declarative LM Calls（2023-10，ICLR 2024）、STORM（2024-02）、MIPROv2（2024-06）、BetterTogether（2024-07）、GEPA: Reflective Prompt Evolution（2025-07）、Recursive Language Models（2025-12）。

## 安裝與使用方式

需求：Python ≥ 3.10（3.4.1 的套件設定為 `>=3.10, <3.16`）。3.5 起預設不裝 LiteLLM，需要時另外安裝。

```bash
pip install -U dspy
# 安裝 main 分支最新版
pip install git+https://github.com/stanfordnlp/dspy.git
```

```python
import dspy
dspy.configure(lm=dspy.LM("openai/gpt-5.4-nano"))

class ExtractEvent(dspy.Signature):
    """Extract event details from an email."""
    email: str = dspy.InputField()
    event_name: str = dspy.OutputField()
    date: str = dspy.OutputField()

extract = dspy.Predict(ExtractEvent)
extract(email=inbox_message)

# 加上工具成為 agent
agent = dspy.ReAct("question -> answer", tools=[search, calc])

# 依指標最佳化
optimizer = dspy.GEPA(metric=accuracy, auto="medium")
optimized = optimizer.compile(extract, trainset=labeled_emails)
optimized.save("extract_v2.json")
```

（官網範例以 `lm = dspy.LM(...)` 建立模型；`dspy.configure` 為 API 參考中列出的設定函式。）

## 適用情境

- 資訊擷取、分類、RAG、多跳問答、agent 等需要穩定品質且可持續改進的 LLM 應用。
- 有標註資料或可定義評分函式，想自動調 prompt 而非手工試錯。
- 需要更換底層模型時，希望重新編譯而非重寫 prompt。
- 研究 prompt 最佳化、LM 程式化方法的學術用途。

## 授權與成本

- 授權：**MIT**。
- 框架免費；費用來自所呼叫的 LLM API。最佳化（compile）過程會大量呼叫模型，官網範例示範以 200 筆資料最佳化約花費 $2.18（官網示範數據，實際依模型與資料而異）。

## 限制與注意事項

- 學習曲線：需要理解 Signature／Module／Optimizer 等抽象，與傳統 prompt 工程思路不同。
- 最佳化效果依賴評估指標與訓練資料品質；沒有好的 metric 難以發揮。
- 編譯過程會產生額外 API 成本與時間。
- GitHub README 內容很精簡，完整文件在 https://dspy.ai 。
- 版本演進快、常有破壞性變更：3.5 換了預設 Adapter、ReAct 實作與 LM 引擎，並移除 `CodeAct`／`ProgramOfThought`；網路上 2024 年以前的教學（含下方的中文文章）很多 API 已經對不上，照抄前先對照官方文件。
- 3.4.1 起舊式自訂 LM（覆寫 `forward()`／`aforward()`）與 OpenAI 風格的 `messages=` 呼叫標示棄用；用 `BetterTogether` 時只 `dspy.configure(lm=...)` 不夠，要對學生程式呼叫 `set_lm(lm)`。

## 中文延伸閱讀

- **[【Day 27】告別提示工程：DSPy 如何革新大型語言模型的應用開發](https://ithelp.ithome.com.tw/m/articles/10348919)**（iThome 鐵人賽，hengshiousheu，2024-09-25；系列「2024 年用 LangGraph 從零開始實現 Agentic AI System」第 27 篇）——用繁體中文介紹 Signature、Module、Optimizer 三個核心概念，附字串簽章與 class 簽章範例、自訂 `dspy.Module`、用 `BootstrapFewShotWithRandomSearch` 最佳化客服問答，以及依資料量挑 optimizer 的經驗法則（約 10 筆用 BootstrapFewShot、約 50 筆加 RandomSearch、300 筆以上用 MIPRO）。下一篇 Day 28 是實作翻譯錯誤偵測。
  - 觀念部分仍適用，但文章寫於 DSPy 2.4/2.5 時期，對照 3.5 有幾處過時：`ProgramOfThought` 已移除；`ChainOfThought` 的中間推理欄位現在叫 `reasoning`（文中是 `rationale`）；optimizer 表中的 `MIPRO` 已由 `MIPROv2` 取代、`BootstrapFewShotWithOptuna` 不在目前的 API 參考裡，也沒有提到現在官方主推的 `GEPA`；文中的官方文件連結 `dspy-docs.vercel.app` 是舊站，現在是 dspy.ai。文中把 DSPy 展開為「Declarative Self-improving Language Programs in Python」，目前官方寫法是 Declarative Self-improving Python。

## 相關工具

- [CrewAI](./CrewAI.md)（多 agent 編排框架）
- LangChain、LlamaIndex（LLM 應用框架，本次未查證）
- GEPA、MIPROv2（DSPy 內建最佳化演算法）
- ColBERTv2（DSPy 內建可用的檢索模型）

## 資料來源

- https://github.com/stanfordnlp/dspy （README）
- https://api.github.com/repos/stanfordnlp/dspy
- https://api.github.com/repos/stanfordnlp/dspy/releases/latest
- https://dspy.ai/current/
- https://api.github.com/repos/stanfordnlp/dspy/releases （3.3.1～3.5.0 release notes）
- https://ithelp.ithome.com.tw/m/articles/10348919
