# 📚 學習資源

搭配 AI coding agent 學習的課程與教材，以及用 AI 輔助閱讀與研究的學習工具。

## 課程 / 教材

### [Learn Docker and K8s](Learn-Docker-and-K8s.md)

開源、互動式的 Docker、Linux、網路與 Kubernetes 學習遊戲。沒有網頁也沒有影片：在 Claude Code、Cursor 等 AI 編輯器中開啟專案，AI 扮演導師 Sarah，帶你在虛構咖啡新創公司的 DevOps 情境中解決問題。教材為英文。

可以做到：
- 用動手解題的方式學 DevOps 入門。
- 一邊用 AI coding 工具，一邊練習容器化與 K8s 基礎。
- 用故障排除情境複習 Docker 網路、儲存、Compose 與 K8s 部署。

### [Learn Harness Engineering](Learn-Harness-Engineering.md)

以專案為主軸的課程，教你替 AI coding agent 打造工作環境、狀態管理、驗證與控制機制。核心主張：模型不變，決定結果是否可靠的是 harness，而不是 prompt 寫得多好。有 15 種語言版本，含繁體中文。

可以做到：
- 讓 Claude Code、Codex 等 agent 在長任務、多 session 中更穩定。
- 理解環境設計如何影響 agent 的表現。
- 不適合想要零程式碼入門、或只關注 prompt 的人。

### [EECS 498 AASE](EECS-498-AASE.md)

密西根大學 2026 秋季 EECS 498-016「Applied Agentic Software Engineering」的公開教材：每講的投影片（Markdown／PDF／PPTX）、上課 live demo 的小型程式庫，以及把 Elephant-Goldfish Model 做成五個 Agent Skills 的 `egm/`。課程從用 Aider 做出 pair-programmer，到自己寫 agent 迴圈、核准層與評測。教材隨進度公開，英文，未附 LICENSE 檔。

可以做到：
- 跟著投影片學 Big Three（context、model、prompt）、規格驅動開發、工具呼叫與 subagents。
- 用 `reset` 腳本建立 demo 工作副本，自己操作 Aider 重現上課示範。
- 安裝 EGM skills，走「設計文件 → 無上下文 reviewer 審查 → 照文件實作 → 嚴格 code review」流程。

### [Hands-On Large Language Models](Hands-On-LLMs.md)

Jay Alammar 與 Maarten Grootendorst 的 O'Reilly 圖解書《Hands-On Large Language Models》官方配套程式碼：12 章 notebook，從 token、embedding、Transformer 內部，到文本分類、分群與主題建模、提示工程、LangChain agent、語意搜尋與 RAG、多模態，再到微調 embedding 模型、BERT 與生成模型（QLoRA SFT、DPO）。每章都有 Colab 連結，免費 T4 GPU 即可。程式碼 Apache-2.0，書需另購，英文。⚠️ 套件鎖在 2024 年中的版本，部分範例需 OpenAI／Cohere 金鑰。

可以做到：
- 照章節在 Colab 動手跑，有系統地從概念學到應用。
- 學會用開源模型做分類、分群、語意搜尋與 RAG。
- 在免費 GPU 上用 QLoRA 微調小模型，並做 DPO 偏好對齊。

### [50 ML Projects to Understand LLMs](ML4LLM-Book.md)

Mike X Cohen 的書《50 ML projects to understand LLMs》配套程式碼：50 個專案，把 GPT-2、BERT 的 hidden states、注意力與 embedding 當成資料，用迴歸、分類、RSA、降維等機器學習方法分析 transformer 內部機制。每個專案有 helper（自己補完）與 solution 兩份 notebook，全部可在 Colab 跑。程式碼 MIT，書需另購，英文。

可以做到：
- 從斷詞、embedding、logits 一路到 attention 與 MLP，逐章拆解 transformer。
- 動手練 logit lens、activation patching、head 靜音、probing 等可解釋性技巧。
- 拿 LLM 當題材練機器學習與資料視覺化。

### [Train LLM From Scratch](Train-LLM-From-Scratch.md)

Fareed Khan 的開源教學：用純 PyTorch（不用 `trl`、`peft`、`transformers`）從零寫出 Transformer，從下載資料、預訓練一路做到 SFT、獎勵模型、PPO／DPO／GRPO 與評測。原始架構與現代架構（RoPE、GQA／MLA、MoE、KV cache）並列，每個階段都能選。MIT，英文。

可以做到：
- 不用 GPU，在筆電 CPU 上約 5 分鐘訓練出會寫英文小故事的小模型。
- 逐行看懂 DPO、PPO、GRPO 等後訓練演算法，並用 GSM8K 比較各階段的效果。
- 用 Streamlit 控制台點選啟動每個訓練階段、看 loss，並和 checkpoint 對話。

### [RLCode Reinforcement Learning](RLCode-Reinforcement-Learning.md)

RLCode 團隊「一個演算法一個檔案」的強化學習範例集，2017 年原版後全面改寫成 PyTorch 2.11＋gymnasium＋uv：Grid World 上的 Policy／Value Iteration、SARSA、Q-Learning、Deep SARSA、REINFORCE，CartPole 上的 DQN、A2C、PPO，Breakout 上的 DQN、PPO，以及 Montezuma's Revenge 的 PPO＋RND 與 Go-Explore。每個檔案開頭附論文出處與更新公式，README 附 Apple Silicon 上的實測訓練時間與分數。MIT，英文。⚠️ 只有程式碼，沒有講義；`wiki/` 安裝指南是 2017 年舊版。

可以做到：
- 照檔名編號從表格式 RL 讀到 DQN、PPO，每個演算法只看一個短檔案。
- 在筆電上跑 Grid World／CartPole，用 pygame 看 agent 學習過程。
- 對照 LLM 後訓練教材裡的 PPO，回頭補傳統 RL 基礎。

### [The Ultimate MoE Training Handbook](MoE-Training-Handbook.md)

Hugging Face 的 Mixture-of-Experts 訓練長篇手冊（Nouamane Tazi、Leandro von Werra、Thomas Wolf，2026-11）：約 7 萬字、數十個互動圖表，以 Megatron-LM 為主，逐項拆解 router、負載平衡、專家數量與大小、upcycling、all-to-all 通訊與部署，多數設定附自家叢集實驗數據。線上免費閱讀，英文；Space 未標示授權。⚠️ 偏實戰，預設讀者已在 GPU 叢集上訓練過 dense 模型。

可以做到：
- 照第 2 章在單節點（或 HF Jobs 租的 8×H200）上從 dense baseline 訓練出第一個 MoE。
- 訓練跑壞時，用「症狀 → 異常訊號 → 章節」的除錯地圖找原因。
- 看懂 DeepSeek、Kimi 等前沿 MoE 的 router、共享專家與負載平衡設計。

### [AI Engineering from Scratch](AI-Engineering-From-Scratch.md)

Rohit Ghumare 的大型開源 AI 工程課程：542 堂課、20 個階段，從數學、ML、深度學習、Transformer、從零做 LLM，一路到 MCP、agent、多 agent 與上線部署。每堂課先不用框架從原始數學寫起，再用 PyTorch 等函式庫做一次，最後產出可重用的 prompt、skill 或 MCP server。程式碼有 Python／TypeScript／Rust／Julia。README 有繁中版，課文是英文。MIT。

可以做到：
- 用 `npx skills add` 安裝家教 skills，在 Claude Code、Codex 裡做入門測驗、拿到個人化學習計畫，一次學一堂課。
- 只走 MCP（17 堂）、Agent Skills（5 堂）或逆向工程等專題路線。
- 下載六冊 EPUB／PDF 電子書，或準備 Claude 認證與 MCPA 考試（非官方教材）。

### [AI Agents for Beginners](AI-Agents-for-Beginners.md)

Microsoft 官方的 AI agent 入門課：18 堂課，每堂有課文、短影片（第 1–13 堂）與 Python notebook，主題涵蓋工具呼叫、Agentic RAG、規劃、多 agent、後設認知、MCP／A2A、context engineering、記憶、電腦操作 agent、本機 agent 與安全。自動翻譯 50 多種語言，含繁體中文（台灣）。MIT。⚠️ 範例用 Microsoft Agent Framework＋Azure Foundry，多數 notebook 需要 Azure 帳號。

可以做到：
- 用繁中課文有系統地入門 agent 設計模式，每堂獨立、可跳著讀。
- 跟著 notebook 用 Microsoft Agent Framework 做出會用工具、能規劃、多 agent 協作的範例。
- 部分範例改接 OpenAI 相容服務，或用 Foundry Local 在本機跑。

### [MIT 6.5940 EfficientML](MIT-6.5940-EfficientML.md)

MIT Han Lab（Song Han）的「TinyML and Efficient AI Computing」課程，最新一期 2026 秋季：剪枝、量化、神經架構搜尋、知識蒸餾、微控制器上的 TinyML，再到 LLM 量化與部署、長 context、ViT、擴散模型與分散式訓練。錄影與投影片公開，lab 多為 Colab。搭配同實驗室的 [llm-awq](https://github.com/mit-han-lab/llm-awq)（AWQ 4-bit 量化與 TinyChat 的官方實作，MIT）。⚠️ 課程材料未標示開放授權；博士班程度，需計算機結構與 ML 基礎。

可以做到：
- 照課表看影片、開 Colab 做剪枝、NAS、量化與筆電上部署 LLM 的 lab。
- 對照 llm-awq 原始碼，看 AWQ 搜尋、W4A16 CUDA kernel 與 TinyChat 推論怎麼實作。
- 注意：作業批改、直播只給 MIT 學生；網路二手介紹有不少過時細節，以官方課程頁為準。

### [Hugging Face Diffusion Models Course](HF-Diffusion-Models-Course.md)

Hugging Face 官方的免費擴散模型課（Jonathan Whitaker、Lewis Tunstall，2022–2023）：4 個單元，從零寫一個小擴散模型、用 🤗 Diffusers 微調與加 guidance、拆解 Stable Diffusion 的 VAE／文字編碼器／UNet／CFG，再到 DDIM inversion 與音訊擴散；每單元附 Colab notebook。Apache-2.0，英文（有社群簡中、日、韓譯本），沒有證書。⚠️ 內容停在 SD 1.x／2.x 世代，沒有 SDXL、DiT、FLUX；部分 SD 2.x checkpoint 已從 Hub 下架，notebook 未鎖套件版本。

可以做到：
- 從原理搞懂文字生圖模型的加噪／去噪、潛在擴散與 classifier-free guidance。
- 在免費 Colab 上訓練並微調小的無條件或類別條件擴散模型，上傳到 Hub。
- 手動組 Stable Diffusion pipeline，做 img2img、inpainting 與 DDIM inversion 編輯。

### [Hugging Face Training Agents Course](HF-Training-Agents-Course.md)

Hugging Face 官方的免費 agent 後訓練課（Sergio Paniego、Ben Burtenshaw，2026-11 起）：把 Qwen3-1.7B 用 SFT、on-policy 蒸餾、GRPO 訓練成會用 Python 工具解 MBPP 題的 coding agent，再到多回合 RL 環境、非同步 RL 與真實 harness；用 TRL，練習全在 HF Jobs 上跑、不需自己的 GPU，完成可拿 Fundamentals／Final 證書。Apache-2.0，英文。⚠️ 目前只上線 Unit 0–2（基礎、SFT），蒸餾、GRPO 與期末專題尚未推出；跑練習要付 HF Jobs 費用（Unit 1–6 估約 $21–22.50）。

可以做到：
- 搞懂 trajectory、trace、rollout、reward 等 agent 訓練名詞，並量測模型在 MBPP 上的基線。
- 用大模型的 agent trace 對小模型做只算 assistant 回合的 SFT，再和基線比較。
- 之後的單元推出後，接著練 on-policy 蒸餾、GRPO 與多回合 RL 環境訓練。

## 學習工具

### [PaperRead](PaperRead.md)

以繁體中文閱讀學術論文的個人研究工作區（EasyRead 的 fork）。結合論文探索、候選清單、閱讀看板、閱讀路徑、心智圖與原文／譯文並排的 PDF 精讀，可接雲端或本地模型。MIT 授權；提供 Windows、Linux 與 Docker 版。

可以做到：
- 依主題或會議／期刊找論文，並整理成待讀清單與看板。
- 為論文產生摘要、心智圖與有順序的閱讀路徑。
- 用中英對照與 AI 標註輔助精讀英文論文。
- 注意：macOS 沒有桌面版；AI 只整理已搜尋到的論文。

### [LearnHarness](LearnHarness.md)

用 AI agent 當家教的桌面 app：先探測你在每個前置概念上懂到哪裡，畫出到目標的依賴圖，再一步步「預測 → 解說 → 檢查」地教，另開練習 session 出變化題。教過的內容存成知識圖譜，之後的課程接著用。模型自備（API 金鑰、ChatGPT／Copilot／Grok 訂閱、Claude Code CLI 或本地 OpenAI 相容端點），資料存本機。AGPL-3.0；macOS、Windows、Linux 都有。

可以做到：
- 搞懂一個難的觀念，並在作答時寫下推理，讓 agent 依你的想法調整教法。
- 附上講義或教科書 PDF，讓 agent 照材料教、直接在投影片圖上標註。
- 累積跨 session 的知識圖譜，從中出練習題。
- 注意：讀到的內容會送到模型服務商；專案很新（v0.x）。

## 怎麼挑

- **想學容器與 K8s**：Learn Docker and K8s。
- **已經在用 coding agent，想讓它更可靠**：Learn Harness Engineering。
- **想要一整學期、有系統的大學課程，或想自己從零寫 agent**：EECS 498 AASE。
- **想要一本圖解完整、從概念到 RAG 與微調都能在 Colab 動手做的 LLM 入門書**：Hands-On Large Language Models。
- **想知道 LLM 內部怎麼運作（可解釋性入門）**：50 ML Projects to Understand LLMs。
- **想用中文有系統地入門 AI agent 概念（設計模式、RAG、MCP、記憶）**：AI Agents for Beginners。
- **想要一套從數學到 agent 上線的完整路線，或讓 coding agent 當家教**：AI Engineering from Scratch。
- **想自己從零訓練一個 LLM，連後訓練與 RL 一起學**：Train LLM From Scratch。
- **想從 Q-Learning 一路讀到 DQN、PPO，看傳統強化學習最精簡的 PyTorch 寫法**：RLCode Reinforcement Learning。
- **已經會訓練 dense 模型，要在叢集上訓練 MoE**：The Ultimate MoE Training Handbook。
- **想學模型壓縮與高效推論（量化、剪枝、TinyML、LLM 部署）**：MIT 6.5940 EfficientML。
- **想從原理學擴散模型與 Stable Diffusion，並用 Diffusers 動手做**：Hugging Face Diffusion Models Course。
- **想學怎麼把小模型後訓練成會用工具的 agent（SFT、蒸餾、GRPO），沒有 GPU**：Hugging Face Training Agents Course。
- **要讀學術論文、想要繁體中文輔助**：PaperRead。
- **想讓 AI 家教針對你的程度教一個難的觀念，並長期累積進度**：LearnHarness。
