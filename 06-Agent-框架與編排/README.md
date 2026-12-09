# 🧠 Agent 框架與編排

建構與組織 AI agent 的工具：寫 LLM 應用與多 agent 系統的框架、coding agent 與它的外掛和 skill 組、建在 coding agent 上的應用工作流，以及 LLM 應用的評測與紅隊工具。知識庫、RAG 與 agent 記憶另見 [🗂️ RAG、知識庫與記憶](../14-RAG-知識庫與記憶/)。

## 框架

### [DSPy](DSPy.md)

Stanford NLP 的 Python 框架：用「簽章」描述任務、用程式組合 AI 系統，再由最佳化器依指標自動調整 prompt 與權重，而不是手調 prompt。

可以做到：
- 建構資訊擷取、分類、RAG、多跳問答、agent 等需要穩定品質的 LLM 應用。
- 有標註資料或評分函式時，自動最佳化 prompt。
- 換底層模型時重新編譯就好，不必重寫 prompt。
- 注意：3.5 版（2026-11）換了預設 Adapter 與 ReAct 實作、移除 CodeAct／ProgramOfThought，2024 年的舊教學很多 API 已對不上。

### [CrewAI](CrewAI.md)

多 agent 協作框架，兩個核心：Crews（以角色分工、自主協作的 agent 團隊）與 Flows（事件驅動、可精確控制的工作流）。

可以做到：
- 做多步驟、多專家角色分工的任務（研究 → 分析 → 撰寫報告）。
- 把自主 agent 包在確定性的業務流程裡。
- 從原型一路用到上線，不必換框架。

### [Pipecat](Pipecat.md)

即時語音／多模態對話 agent 框架：把語音辨識、LLM、語音合成與傳輸層串成管線，一般語音互動延遲約 500–800ms。

可以做到：
- 語音助理、客服或電話接聽 bot。
- AI 陪伴、教練、會議助理、角色扮演。
- 語音 + 視訊 + 影像的多模態介面；多個專家 agent 互相交接的語音系統。

### [Swamp](Swamp.md)

讓 coding agent 把自動化拆成可重複使用的 behavior、再接成 workflow 的 CLI（Elder Swamp Club）。Behavior 由 TypeScript 型別加 YAML 定義組成，workflow 是用 CEL 串資料的 DAG，另有 extension registry、vault、版本化 datastore 與完整執行紀錄；定義檔都在 repo 裡、可先審查再執行。`swamp repo init` 會把 skill 寫進 Claude Code、Cursor、Codex、Kiro 等九種 agent。範例偏雲端維運與稽核。

可以做到：
- 讓 agent 盤點雲端資源、稽核 DNS、檢查伺服器健康，產出可重跑的 workflow 而不是一次性對話。
- 做憑證輪替這類要存密鑰的自動化，密鑰從 vault 注入並在輸出中遮蔽。
- 加人工核准關卡、排程執行、遠端 worker；把執行資料放 S3 供團隊共用。

⚠️ 每個指令都要 swamp-club.com 帳號（個人免費，團隊依人數付費）；預設開啟使用遙測（`swamp config set telemetry.collection disabled` 可關）。原始碼 AGPLv3，官方執行檔為商業授權。

## Coding agent

### [Cline](Cline.md)

開源自主 coding agent，有 VS Code 擴充套件、CLI、桌面 App 與 SDK。以 Plan／Act 模式和人工核准讓使用者保有控制權，不綁定模型供應商。

可以做到：
- 在 IDE 裡讓 agent 實作功能、重構、修 bug，並逐步審核 diff。
- 自由切換模型，包含本地模型。
- 在 CI/CD 裡做自動審查與修測試；用 SDK 自建內部 coding agent。

### [dsh-superagent](dsh-superagent.md)

DeepSeek 的主動式 coding agent 研究原型，以 DeepSeek Harness bundle 執行、負責一個 GitHub repo：監聽 GitHub（選用：飛書），允許清單上的人 @ 它時開工單，在獨立的 session 與目錄裡完成工作，再回原對話回覆或開 PR；之後的討論會自動送到負責的 executor。原則是「盡量少佔用人的注意力」：接單確認一次、工作時安靜、有結果才出聲。主動工作要符合團隊寫的規則，預設只記錄不執行（`observe`）。附面板列出需要人處理的事。MIT。

可以做到：
- 讓 agent 以團隊成員身分常駐 repo，從 Issue 留言接單、開 PR、跟進 review 與 CI。
- 在飛書群裡 @ bot 派工給 coding agent。
- 依團隊規則主動處理某類事（例如 dependabot PR），先觀察它會怎麼做再開 `auto`。

⚠️ 官方聲明是研究原型、非正式產品；worker 以 `danger-full-access`、操作者的 OS 帳號執行且不需核准，建議用只放 agent 憑證的專用 OS 帳號。

## Coding agent 外掛與 skill 組

### [Claude Octopus](Claude-Octopus.md)

Claude Code 外掛，讓 Codex、Gemini 等多個模型對同一任務各自作答、互相審查與辯論，在出貨前揭露分歧。平常用 Claude Code 原生功能，需要多模型意見時才呼叫 `/octo:*`。

可以做到：
- 重要架構決策或技術選型時，取得多個模型的獨立意見與對抗式辯論。
- 讓不同廠商的模型交叉檢查程式碼與資安審查的盲點。
- 把既有的 ChatGPT、Copilot、Cursor 訂閱納入審查流程。

### [pstack](pstack.md)

把 Cursor 的 pstack skill 組移植到 Claude Code、Codex、GitHub Copilot、Pi 的版本。對 `poteto-mode` 說出目標，它會挑對應流程，經過調查、設計、委派、多模型審查與驗證，交回修正和證據。

可以做到：
- 修 bug 時先重現、再調查、修正、重跑失敗案例，附上前後證據。
- 用 `arena` 平行嘗試多種解法、用 `interrogate` 讓三個模型挑一份 diff 的毛病。
- 用 `babysit`、`fix-ci` 照顧 PR 直到可合併；用 `reflect`、`correct` 把教訓寫回 skill。

### [agency-agents](agency-agents.md)

230 多個專業 agent 人設的合集，每個是一份 `.md`，定義角色身分、工作流程、交付物與成功指標，橫跨工程、設計、行銷、銷售、資安、遊戲開發等部門。

可以做到：
- 一次替 Claude Code、Cursor、Codex 加上大量專業子 agent。
- 用多角色分工模擬一個小型團隊，完成 MVP、行銷活動等。
- 當撰寫自訂 agent 人設的範本。

### [yao-meta-skill](yao-meta-skill.md)

用來製作 skill 的 skill：把重複的工作流程、prompt、SOP 整理成可跨平台安裝的 agent skill，並負責評測、打包、發布審查與迭代（2.0 版自稱「Skill OS」）。依重要性分 Scaffold／Production／Library／Governed 四種模式，從同一份中介表示編譯出 Claude、OpenAI、通用 Agent Skills 與 VS Code 套件；trigger description 會經過盲測與對抗性測試。另附 skill 發布前的安全政策。MIT，beta。

可以做到：
- 把團隊散落的流程整理成可安裝、可維護的 skill，並產出審查報告。
- 同一個 skill 同時發給 Claude、Codex、VS Code 等多個平台。
- 系統化地測試 skill 會不會誤觸發或搶走其他 skill 的路由。
- 建立團隊內部發布 skill 前的安全審查流程。

### [TokenEconomizer](TokenEconomizer.md)

Microsoft Research 與 UC Berkeley 的 coding agent 成本控制外掛，支援 Claude Code、Codex、Copilot CLI、Pi。不改 agent 本身，從同一個 repo 過去的 session 學經驗：記住 repo 的事實（micro-skills）、排除一直沒用到的工具（tool pruning）、在卡進失敗迴圈時提示換方法（loop guard）。Apache-2.0。

可以做到：
- 在常用的 repo 裡降低 coding agent 的 token 成本（論文自述 SWE-Bench 上平均降 18.4–30.9%）。
- 自動把沒用到的工具與 MCP server 從 agent 設定中排除，一個指令就能還原。
- 偵測 agent 原地打轉並提示換方法，但不會自己中斷。

⚠️ v0.1.0，支援的 agent 版本範圍很窄；成效數字為作者自己的量測。

### [desloppify](desloppify.md)

讓 coding agent 把 vibe coding 出來的程式碼整理乾淨的 harness（Python 3.11+）：機械式偵測（死碼、重複、複雜度、測試缺口）加上 LLM 主觀審查（命名、抽象、模組邊界），算出 0–100 的健康分數，再照排好優先順序的佇列 `next` → 修 → `resolve` 反覆進行。狀態存在 `.desloppify/`，可跨 session 推進；分數設計成難以刷分。支援 Claude Code、Codex、Cursor、Copilot 等，29 種語言。

可以做到：
- 讓 agent 有系統地整理 AI 生成的 codebase：結構、命名、重複、錯誤處理一致性。
- 跨多個 session 持續重構，進度不會每次歸零。
- 在 CI 設整體程式碼品質門檻；產生分數徽章放在 README。

⚠️ 授權為作者自訂的 OSNL，非 OSI 開源：內部使用免費，非開源公司把它包進產品散布要依營收付費。分數有 75% 來自 LLM 審查。

### [Matt Pocock Skills](Matt-Pocock-Skills.md)

TypeScript 教育者 Matt Pocock 的個人 skill 組（「Skills for Real Engineers」），約 27 個短小、可組合的純 Markdown skill，支援 Claude Code、Codex、Copilot、Gemini CLI 等。核心是先讓 agent 追問到雙方對齊（`/grill-me`、`/grill-with-docs`），再走 spec → 工單 → TDD 實作 → 兩軸 code review 的流程，並用術語表與 ADR 建立專案共用語言。MIT。

可以做到：
- 動手前讓 agent 把需求與設計問清楚；替專案建立 `GLOSSARY.md` 與 ADR。
- 把對話轉成 spec 與工單，再以紅-綠-重構的 TDD 實作、平行子 agent 審查。
- 用 `diagnosing-bugs` 有紀律地除錯；用 `improve-codebase-architecture` 定期找可重構成深模組的地方。

### [Superpowers](Superpowers.md)

Jesse Vincent（Prime Radiant）的 coding agent 開發方法論：15 個**自動觸發**的 skill，靠 SessionStart hook 讓 agent 每個任務前先找相關 skill。流程是追問需求寫設計 → git worktree 隔離 → 拆成 2–5 分鐘的小任務計畫 → 每項派子 agent 以 TDD 實作並兩階段審查 → 收尾 merge／PR。支援 Claude Code、Codex、Cursor、Gemini CLI、Copilot CLI 等十多種 agent。MIT。

可以做到：
- 讓 agent 照核准的計畫自主開發好幾個小時，不偏離設計。
- 不必記指令，TDD、系統化除錯、完成前驗證會自動套用。
- 用 `diagnosing-superpowers` 分析某次 session 裡 skill 為什麼沒照預期觸發。

⚠️ 流程是強制的，TDD skill 會刪掉沒先寫測試的程式碼；brainstorming 的視覺輔助預設會回報版本號（`SUPERPOWERS_DISABLE_TELEMETRY` 可關）。

### [ECC](ECC.md)

大型「agent harness 作業系統」：71 個 agent、314 個 skill、98 個指令，加上 hooks、20 多種語言規範包、跨 session 記憶、從 session 自動學習的 instincts，以及掃描 agent 設定的 AgentShield。Claude Code 為主要平台，Codex、Qoder 有原生 plugin，其他為 beta 或實驗性轉接。MIT，另有付費 GitHub App（ECC Pro）。

可以做到：
- 一次取得規劃、TDD、審查、修 build、重構、各語言審查等現成 agent 與 skill。
- 讓 agent 從過去的 session 累積 instincts，再演化成 skill；從 git 歷史產生 skill。
- 用 AgentShield 稽核 prompt、hooks、MCP、權限與機密；用 GateGuard 擋破壞性指令。

⚠️ 體積很大，全裝會吃 context，建議用選擇性或 minimal 安裝；只從官方管道安裝，同一個 harness 不要疊加安裝方式。

### [claude-work-mode](claude-work-mode.md)

Claude Code 外掛，用一個 `/work-mode` 指令切換 session 的工作模式：`auto` 讓 Claude 不為本機檔案、本機 commit、測試這類可還原的步驟停下來問，對外、不可逆的動作記下來最後一次回報；`out` 把可驗證的批次工作外包給子 agent 或外部 CLI（`codex exec`、`gemini`），主執行緒負責驗證；`wrap` 停止開新方向、收尾並列出待決事項。模式可疊加，說明只送一次、不會每輪佔 context。選用的 `work-mode-gates` 在 `auto` 下把三個 hook 的「詢問」改成「拒絕並說明做法」。MIT。

可以做到：
- 讓 Claude Code 自己跑完一段工作，確認提示集中到最後一次處理。
- 把大量擷取、分類、摘要丟給較便宜的子 agent 或其他廠商的 CLI，省主模型的 context。
- Session 收尾時整理出附標籤與建議的決策清單；在自己的 hook 裡依目前模式改變行為。

⚠️ 2026-11-08 才建立（v0.5.0）；模式只是給模型的指示，不是權限控管。需要 Claude Code 2.1.314 以上。

## 應用工作流

### [AI Job Search](AI-Job-Search.md)

建在 Claude Code 上的求職工作流框架：`/setup` 從你的文件建立個人檔案，`/scrape` 搜尋職缺、`/rank` 批次評分，`/apply` 先檢查職缺有無隱藏指令再評估適配度，由起草 agent 與全新 context 的審稿 agent 產出 LaTeX CV 與求職信，並反覆編譯到頁數正確、通過 ATS 文字層檢查；另有面試準備、結果追蹤、Gmail／Notion 同步。內建職缺網站以丹麥為主，可用 `/add-portal` 擴充。MIT。

可以做到：
- 替每個職缺量身改寫 CV 與求職信，只用個人檔案裡真的有的經歷。
- 產出 ATS 可解析、CV 剛好 2 頁、求職信剛好 1 頁的 PDF。
- 依面試階段產生準備包並模擬面試；追蹤申請狀態、起草追蹤信。

⚠️ Fork 一定公開，而個人資料會寫進受版本控制的檔案，自用請建私人 repo；agent 會讀不受信任的職缺內容，寄出前請自己檢查。

### [HireReady](HireReady.md)

給 Codex、Claude Code、Gemini CLI、Grok Build 與網頁版 Claude／Gemini／Grok 用的履歷評測 skill：把你的履歷和同職涯階段的公開同儕（至少 50 人才給百分位）及現有職缺比較，跑本機 ATS 解析檢查，產出雙分頁 HTML 報告（市場評估、逐條 bullet 審查），再一次一題追問你實際做了什麼來改寫，隨時可匯出可編輯的 Word 履歷。只改措辭與取捨、不捏造經歷，也不建議去做新專案。

可以做到：
- 了解履歷在同階段求職者中的大致位置與根據，以及履歷是低估還是高估了你。
- 透過追問把平淡的 bullet 改寫成有 ownership、方法與成果的版本，每條都先讓你確認。
- 投遞前在本機檢查 PDF／Word 的文字層與閱讀順序能否被 ATS 正確解析。

⚠️ 2026-11-30 才建立的個人專案，repo 沒有授權檔；報告的同儕資料庫會列出公開找到的真實人名與來源，分享前請留意。

### [PaperOrchestra](PaperOrchestra.md)

Google Cloud AI Research 的多 agent 論文寫作框架：大綱、文獻回顧、分節撰寫、修潤、畫圖各由專門 agent 負責，把點子文件與實驗紀錄轉成套用會議模板（內建 CVPR、ICLR）的 LaTeX 稿件，文獻透過 Semantic Scholar 搜尋整合；附 Streamlit 介面與自動評測腳本。預設用 Gemini 3.1 Pro。Apache-2.0。

可以做到：
- 從研究點子與實驗紀錄產出含文獻回顧、引用與圖表的投稿格式 LaTeX 初稿。
- 用 plotting agent 從實驗數據寫程式畫圖，並自我批評修正。
- 用 autoraters 評估論文與文獻回顧品質、引用 F1。

⚠️ 非 Google 官方支援產品；論文的評測資料集尚未釋出；生成內容與引用需人工查核。

### [last30days](last30days.md)

Matt Van Horn 的研究 skill：`/last30days <主題>` 同時搜尋 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub 等平台過去 30 天的內容，依讚數、觀看與預測市場賠率排序、跨平台合併同一事件，再寫成附出處的摘要。Reddit、HN、Polymarket、GitHub 免設定，其他來源靠設定精靈或自備金鑰。另有探索熱門話題、公司專利與徵才「秘密訊號」、排程追蹤與本機研究資料庫。支援 Claude Code、Codex、Cursor、Gemini CLI、OpenClaw 等。MIT。

可以做到：
- 開會或拜訪前，掌握一個人或一家公司這個月在做什麼、社群怎麼評價。
- 比較工具、追 AI 新做法，看真實使用者的討論而不是 SEO 文章。
- 找快要爆紅的話題當選題；定期追蹤關鍵字並推送到 Slack。

⚠️ X 預設用你已登入瀏覽器的 cookie 爬取（作者自承有帳號風險），以登入帳號搜尋 Reddit 可能違反 Reddit 條款，兩者都會先徵詢同意；設了推理金鑰時，內容片段會送到該 LLM 供應商排序。

### [Fabric](Fabric.md)

Daniel Miessler 的開源 prompt 模板庫＋命令列工具：把常用任務整理成 267 個 Markdown 格式的 **Pattern**（`extract_wisdom`、`analyze_claims`、`summarize_paper`、`create_micro_summary` 等），可直接貼進任何聊天介面，或用 Go 寫的 `fabric` CLI 把 stdin、YouTube 字幕、網頁丟給指定 Pattern 與模型。支援 OpenAI、Anthropic、Gemini、Ollama、LM Studio 等數十家供應商，另有 prompt 策略（CoT、ToT 等）、REST API 與 Ollama 相容模式。MIT。

可以做到：
- `fabric -y <YouTube 網址> -p extract_wisdom -g zh-TW -o 筆記.md`，一行把有字幕的影片變成繁中重點筆記。
- 對新聞或公關稿做事實查核、把會議記錄濃縮成決策與下一步、摘要論文。
- 不寫程式，只拿 Patterns 當高品質 prompt 範本；或把它串進 shell 腳本與 Obsidian。

⚠️ `-y` 只能處理有字幕的影片，且需另裝 yt-dlp；Patterns 是英文，要中文輸出得加 `-g zh-TW`；網頁擷取會經過 Jina AI，機密內容請用本機模型。

## LLM 評測

### [DeepEval](DeepEval.md)

Confident AI 的 LLM 評測框架，寫法像 Pytest：30 多種現成指標（G-Eval、幻覺、RAG、agent 任務完成度與工具正確性、多輪對話、MCP），可評整條 agent 軌跡。評測為主，紅隊不是重點。Apache-2.0。

可以做到：
- 用 Python 替 RAG、chatbot、agent 寫品質測試，`deepeval test run` 放進 CI。
- 換模型或改 prompt 前後做回歸比較；評估 agent 是否用對工具與 MCP。
- 產生合成測試資料，跑 MMLU、GSM8K 等標準基準。

### [Promptfoo](Promptfoo.md)

LLM 應用的評測、回歸測試與紅隊工具：用 YAML 定義 prompt、模型與測試案例，在本機執行。MIT。

可以做到：
- 並排比較不同模型與 prompt 的輸出。
- 把 LLM 應用的品質回歸測試放進 CI/CD。
- 上線前對 chatbot、RAG、agent 做紅隊測試（prompt injection、資料外洩、越權、有害輸出），並為 OWASP LLM Top 10 等合規需求準備證據。

## 怎麼挑

- **寫 LLM 應用程式**：要自動最佳化品質用 DSPy，要多角色協作用 CrewAI，要語音即時對話用 Pipecat；想讓 coding agent 把維運、稽核等重複工作做成可版控、可重跑的 workflow 用 Swamp（需註冊帳號）。
- **寫程式的 agent**：在 IDE 裡逐步審核用 Cline；想讓 agent 常駐 GitHub repo（或飛書群）、由團隊 @ 它派工並開 PR 用 dsh-superagent（研究原型）。
- **替 Claude Code 等 agent 加能力**：多模型審查用 Claude Octopus；從調查到驗證的固定工作流程用 pstack；現成角色用 agency-agents；用 Claude Code 做遊戲見 [🎮 遊戲引擎 × Agent](../13-遊戲引擎-×-Agent/) 的 Claude Code Game Studios；自己做 skill 並在發布前做安全審查用 yao-meta-skill；降低 agent 在常用 repo 的 token 成本用 TokenEconomizer；讓 agent 有系統地整理 AI 生成的程式碼、追一個品質分數用 desloppify；想要輕量、可自行修改的「先追問對齊 → spec → TDD → 審查」工程紀律用 Matt Pocock Skills；同樣的流程想自動套用、讓 agent 照計畫長時間自主開發用 Superpowers；想一次裝齊大量 agent、skill、語言規範、記憶與資安掃描用 ECC（記得挑選安裝）；想切換做事節奏（少問一點自己跑完、把批次工作外包、收尾整理決策）用 claude-work-mode。
- **用 Claude Code 跑求職流程**（找職缺、客製 CV 與求職信、面試準備）：AI Job Search；只想評測並修改一份履歷（同儕比較、ATS 檢查、逐條追問改寫、匯出 Word），且想用 Codex、Gemini 或網頁版：HireReady。
- **把研究點子與實驗紀錄寫成 LaTeX 論文初稿**（含文獻回顧與圖表）：PaperOrchestra。
- **研究某個人、公司或話題最近 30 天的社群動態**（Reddit、X、YouTube、HN、Polymarket 等）：last30days。
- **把 YouTube、Podcast、文章、會議記錄變成格式固定的摘要或筆記**，或想要一套現成 prompt 範本庫：Fabric。
- **和文件對話、建知識庫、讓 agent 記住事情**：見 [🗂️ RAG、知識庫與記憶](../14-RAG-知識庫與記憶/)。
- **評測自己的 LLM 應用**：在 Python 裡寫細緻的 agent／RAG 評測用 DeepEval；用 YAML 設定、比較多個模型或要做紅隊測試用 Promptfoo（其他資安工具見 [🔐 資安](../09-資安/)）。
