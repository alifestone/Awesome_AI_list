# HireReady

- **分類**：Agent 框架與編排 / 應用工作流
- **連結**：https://github.com/Charliecl-Lau/HireReady

## 概述

HireReady 是一個 agent skill（`benchmark-resume`），讓 Codex、Claude Code、Gemini CLI、Grok Build 或網頁版 Claude／Gemini／Grok 扮演技術招募者、用人主管與人才研究員：把你的履歷和同職涯階段的公開同儕比較，產出一份本機開啟的雙分頁 HTML 報告，再以一問一答的方式和你修改每條 bullet，最後匯出可編輯的 Word 履歷。

它的重點是「誠實定位」而不是「把履歷寫得更厲害」：資格固定不變，只改措辭、層次與要放哪些既有專案；不建議你去做新專案、考證照或補技能；不把「計畫要用」寫成「已採用」、不把團隊成果算成個人功勞。可驗證的同儕少於 50 人時不給百分位。

查閱時（2026-12-03）GitHub 顯示 6 stars、0 forks，共 12 個 commit；repo 建立於 2026-11-30，最後 commit 2026-12-03，沒有 release。

## 核心功能／特色

### 兩階段流程

1. **評測**：附上 PDF 或 Word 履歷（可選附目標職缺），agent 先凍結一份「招募者第一眼讀到什麼」的基準，跑本機 ATS 解析檢查，再上網研究市場與同儕，產出 HTML 報告後暫停讓你閱讀。
2. **修改**：從影響最大的 bullet 開始，一次問一個問題（你實際做了什麼、改變了什麼），每次回答後並列原文與建議改寫讓你確認或修正。隨時輸入 **export now** 匯出 Word，問到一半也可以。

只想改一條 bullet 時，可直接說「Use `$benchmark-resume` to refine this bullet for [role]」，不做市場研究、不給市場評等。

### 報告內容

| 分頁 | 內容 |
| --- | --- |
| **Market assessment** | 執行摘要（證據足夠時給估計百分位與不確定範圍、優勢、限制，履歷是低估還是高估你）、本機 ATS 解析結果、同儕基準矩陣（top 1%／5%／25%／50% 對照你，涵蓋學歷、專業範疇、專案複雜度、研究深度、ownership、影響、外部肯定等）、加權評分卡、至少 10 家雇主的現有職缺比對（可取得時）、同儕資料庫（每人一列並附來源） |
| **Resume audit & fixes** | 逐條引用原 bullet：字面訊息、招募者可能的推論、更強的同儕證據、缺少的細節、保留證據的改寫與追問；依篩選影響排序的修改建議 |

報告為單一 HTML 檔，只用內嵌 CSS，沒有 JavaScript、追蹤器或外部資源；分頁可用鍵盤操作。repo 附一份虛構的[範例報告](https://github.com/Charliecl-Lau/HireReady/raw/refs/heads/main/examples/sample-review.html)。

### 評測規則（摘自 SKILL.md）

- 同儕樣本來自公開的 LinkedIn 個人頁、作品集、GitHub、學生與實驗室名單、公開履歷、雇主公告與黑客松頁面；必須打開來源（不能只看搜尋摘要）、去重、記錄查詢與納入理由，並以「被錄取當時」的階段比對
- 評分卡權重：專業經驗 20%、技術深度 20%、專案複雜度 15%、影響 15%、ownership 10%、研究 10%、學歷 5%、外部肯定 5%；SKILL.md 明說評分不是百分位，1%／5% 等標籤只是示意錨點
- 只用專業事實，不推斷敏感特徵、不蒐集同儕的聯絡方式
- ATS 檢查在本機抽取原檔文字層、比對閱讀順序與欄位，不上傳到第三方 ATS 服務；明說這只是近似篩檢，不是廠商分數或錄取保證；匯出 Word 後會對新檔再檢查一次

## 技術架構或運作原理

- 本體是一份純 Markdown 的 `skills/benchmark-resume/SKILL.md`，加上報告範本 `assets/report-template.html`、圖示與 `agents/openai.yaml`；沒有自己的程式邏輯，網路搜尋、檔案讀寫與 Word 產生都靠 agent 宿主提供的工具
- `install.py`（Python 3）把 skill 與報告範本複製到 Claude Code、Gemini CLI 或 Grok Build 的個人 skill 資料夾，已安裝時會先回報
- `web/` 下有給網頁版用的 Claude skill ZIP 與 Gemini Gem／Grok 用的工作流程文字檔（由 `web/build.py` 產生）

## 安裝與使用方式

用 Skills CLI（Codex、Claude Code、Gemini CLI，`AGENT_ID` 換成 `codex`、`claude-code` 或 `gemini-cli`）：

```bash
npx --yes skills add Charliecl-Lau/HireReady --skill benchmark-resume --agent AGENT_ID --global --yes
```

或從 clone 下來的 repo 手動安裝：

```bash
python install.py claude   # 之後在 Claude Code 執行 /benchmark-resume 並附履歷路徑
python install.py gemini   # 之後 /skills reload，請 Gemini 用 benchmark-resume
python install.py grok     # Grok Build 執行 /benchmark-resume
# Codex：把 skills/benchmark-resume 複製到 ~/.agents/skills/，用 $benchmark-resume 呼叫
```

網頁版：Claude 需開啟程式碼執行並上傳 `web/HireReady.zip` 為 skill；Gemini 建一個 Gem 並把 `web/HireReady.txt` 加進 Knowledge；Grok 每次對話都要把 `HireReady.txt` 和履歷一起附上。

## 適用情境

- 想知道自己的履歷在同階段（例如應屆、實習、初階工程師）求職者中大概落在哪裡，以及根據是什麼
- 覺得自己的經歷被寫得太平淡，想透過追問挖出真正的貢獻與成果，但不想讓 AI 捏造數字
- 投遞前想先在本機檢查履歷能不能被 ATS 正確解析
- 想要一份可編輯的 Word 履歷，而不是 LaTeX 或 PDF

## 授權與成本

- **授權**：查閱時 repo **沒有 LICENSE 檔**，GitHub 也未偵測到授權；依著作權預設，未經作者授權不得重製或修改散布，自用前可留意作者是否補上授權。
- **成本**：skill 本身免費；需使用支援 skill 的 agent 或網頁版訂閱。完整評測要大量網路搜尋並打開至少 50 位同儕的來源頁面，會花不少 token 與時間。

## 限制與注意事項

- **非常新的個人專案**：2026-11-30 才建立，6 stars、沒有 release，尚無社群驗證。
- **百分位只是估計**：同儕樣本是公開可找到的人，偏向有公開履歷或 LinkedIn 的族群；SKILL.md 本身也承認這樣的樣本無法決定母體分位，極端尾端常會標為無法估計。
- **同儕資料庫含真實人名**：報告會列出公開資料中找到的同儕姓名、學歷、去向與來源網址；雖只用專業資訊，分享報告前請留意。
- 職缺比對、網路研究與 Word 匯出的品質取決於宿主 agent 有哪些工具；沒有瀏覽或檔案工具時會退化（例如只能給可複製的 HTML 原始碼）。
- 履歷內容會送到你使用的 LLM 供應商；「本機」指的是 ATS 解析不經第三方服務，不代表模型在本機執行。
- 用 Skills CLI 安裝時，若遙測開啟會向 skills.sh 回報匯總安裝次數。
- 範本與提示詞為英文，主要針對技術職履歷。

## 相關工具

- [AI Job Search](AI-Job-Search.md)：同樣處理履歷與 ATS 檢查，但是完整的求職流程（找職缺、逐職缺客製 LaTeX CV 與求職信、面試準備、追蹤）；HireReady 只專注在評測與修改一份履歷
- [Fabric](Fabric.md)：也是可貼進任何聊天介面的 prompt／工作流程

## 資料來源

- https://github.com/Charliecl-Lau/HireReady
- https://raw.githubusercontent.com/Charliecl-Lau/HireReady/HEAD/README.md
- https://raw.githubusercontent.com/Charliecl-Lau/HireReady/HEAD/skills/benchmark-resume/SKILL.md
- https://api.github.com/repos/Charliecl-Lau/HireReady
