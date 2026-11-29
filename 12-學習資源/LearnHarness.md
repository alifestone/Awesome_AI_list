# LearnHarness

- **分類**：學習資源 / 學習工具（用 AI agent 當家教的桌面 app：先測你懂多少，再規劃、教學、出練習題）
- **連結**：https://github.com/amosblomqvist/learnharness
- **官網／下載**：https://learnharness.ai

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：作者 Amos Blomqvist。倉庫 2026-10-16 建立，截至 2026-11-29 約 1.3 萬星、1.6 千 fork，最新版 v0.7.0（2026-11-21），更新很頻繁（11 月內 0.6.0 → 0.7.0）。AGPL-3.0。TypeScript，有測試、詳細文件與外掛 API。

## 概述

LearnHarness 不是直接丟一段解說給你，而是把「學一件難的東西」拆成 agent 跑的流程：先找出你在每個前置概念上懂到哪裡，再排出從現在到目標的依賴圖，一步一步教，並用另外的練習 session 讓知識真的能用。你在作答時可以寫下（或口述）自己的推理與不確定之處，agent 據此決定下一步要教什麼。教過的內容會整理成持久的知識圖譜，之後的課程與練習可以接著用。

## 核心功能／特色

- **Teach 模式四步驟**：
  1. **Measure**：教之前先探測你在每個前置概念上的程度，參考答案、自評信心與你寫的思考過程
  2. **Plan**：畫出從起點到目標的依賴圖，可以看、可以用自然語言要求修改；發現你的理解跟預期不同時會調整
  3. **Teach**：每步都建立在你已經懂的東西上，流程是「先預測 → 看解說 → 檢查理解」，誤解先修正再往下教
  4. **Practice**：另開 session 出變化題，不先告訴你要用哪個觀念；題目與提示會依你的推理調整，題目結束才揭曉模型的解答
- **Thinking 欄位**：每題都能寫下推理、疑問與反應，可打字或用 Deepgram 語音輸入（`Mod+D`）
- **知識圖譜**：教過的內容存成「命題」與「推理鏈」，連回來源 session；也能匯入筆記（`.md`、`.txt`、`.tex`、`.pdf` 等，PDF 在本機轉文字、不做 OCR）。圖譜只存觀念與關聯，**不存你的熟練度分數**
- **帶入本機檔案**：桌面版可用迴紋針或拖曳附加任何檔案／資料夾，只傳路徑、不上傳；教師 agent 能直接從 PDF 頁面裁出圖（例如投影片上的示意圖）並加箭頭與標註
- **其他教學工具**：背景查資料（Tavily、Brave、Exa、Firecrawl、Ollama 託管搜尋）、生成視覺化解說、互動示範、手繪板、TeX 程式碼區塊
- **System prompt 可見可改**：每個 agent 的 prompt 都能在設定裡檢視與編輯
- **外掛**：本機信任外掛可擴充題型、練習題、提交方式與 UI，附範例

## 技術架構或運作原理

TypeScript 寫的本機伺服器＋前端，桌面版用 Electron 打包。模型分三個槽位：**Strong**（新 session 預設）、**Cheap**（背景工作）、**Vision**，沒有預設模型，要自己選。

模型來源：

- 各家 API 金鑰
- 訂閱帳號登入：ChatGPT、GitHub Copilot、Grok
- 已安裝並登入的 **Claude Code CLI**（v2.1.259 以上，預設關閉，要在設定裡開啟）：LearnHarness 自己跑 agent 迴圈，關掉 CLI 內建工具、hooks、slash command 與 `CLAUDE.md`，透過帶 token 的本機 MCP bridge 提供自己的工具
- 一個自訂的 OpenAI 相容端點，可以接本地模型伺服器（LearnHarness 不會幫你下載模型）

所有對話、圖譜、設定與金鑰都存在本機，學習紀錄是可以直接打開的純文字檔。

## 安裝與使用方式

從 [learnharness.ai](https://learnharness.ai) 或 [GitHub Releases](https://github.com/amosblomqvist/learnharness/releases) 下載：

- **macOS（Apple Silicon）**：已簽章公證的 DMG
- **Windows（x64）**：安裝檔未簽章，會跳 SmartScreen 警告
- **Linux（x64）**：AppImage 或 `.deb`

三個平台都支援 app 內更新。

1. 到 **Settings → Providers** 設定模型連線，選好 Strong／Cheap／Vision 模型
2. 選 **Teach**，描述你想搞懂什麼，agent 會先探測程度、提出計畫
3. 想做題目就選 **Practice**，從圖譜挑材料或直接描述範圍

從原始碼跑：

```bash
npm ci
npm run plugins:setup
npm run dev        # http://localhost:3000
```

## 適用情境

- 想真正搞懂一個難的主題（數學、物理、演算法、論文裡的觀念），而不是讀完一段 AI 解說就以為懂了
- 手上有課程講義、教科書 PDF，想讓 AI 家教照著材料教、直接在投影片圖上標註
- 長期學一個領域，希望每次上課都能接著之前的進度，而不是每次從頭解釋
- 已經有 Claude Code 或 ChatGPT 等訂閱，想拿來當家教，不想另外付平台費

## 授權與成本

- **授權**：AGPL-3.0。
- **成本**：app 免費，沒有訂閱或加價。模型費用看你用的 API、訂閱或本地設定；app 內的費用估算只算已知的 API 價格，訂閱、Claude Code CLI 與自訂端點不計價。語音輸入（Deepgram）與網路搜尋要另外的服務金鑰。

## 限制與注意事項

- **資料在本機，但不是離線處理**：教學時的內容、讀到的檔案會送到你設定的模型服務商
- **檔案工具權限很廣**：雖然是唯讀，但能讀伺服器使用者可讀的任何檔案，不限於你附加的資料夾；只擋已知的憑證與私密路徑
- **自評信心只是自評**：圖譜裡有某個命題不代表你真的懂或記得
- 匯入 PDF 不做 OCR，純圖片頁面會被跳過
- Claude Code CLI 模式下，`CLAUDE.md` 隔離在最低支援版本上還沒實測驗證；帳單由 CLI 自己的設定決定，不保證只用訂閱額度
- Windows 安裝檔未簽章
- 教學品質取決於你選的模型；專案很新（v0.x，一個半月），open issue 約 700 個

## 相關工具

- [PaperRead](./PaperRead.md)：專門讀學術論文的工作區（摘要、閱讀路徑、對照精讀）；LearnHarness 則是針對「理解一個觀念」做探測、規劃與練習
- [AI Engineering from Scratch](./AI-Engineering-From-Scratch.md)：可以讓 coding agent 當家教的課程，內容是固定的 AI 工程教材
- [Learn Harness Engineering](./Learn-Harness-Engineering.md)：名字相近但無關，那是教你替 coding agent 打造 harness 的課程

## 資料來源

- https://github.com/amosblomqvist/learnharness
- https://github.com/amosblomqvist/learnharness/blob/main/docs/getting-started.md
- https://github.com/amosblomqvist/learnharness/blob/main/docs/claude-code.md
- https://github.com/amosblomqvist/learnharness/releases/tag/v0.7.0
