# OpenHack

- **分類**：資安 / 滲透測試
- **連結**：https://github.com/openhackai/OpenHack
- **官網**：https://openhack.com

## 原清單說明

原清單只列 GitHub、官網與一篇中文介紹文章的連結，沒有說明。

> **查證結果**：OpenHack, Inc. 開源的本機 AI 資安掃描器，同一套工具做原始碼審查和執行中網頁應用的滲透測試。官網賣的是另一套託管／企業版（OpenHack Pro），功能不完全相同。

## 概述

OpenHack 在本機跑一個儀表板，做兩件事：

- **原始碼掃描**：讀程式碼找漏洞，質疑每個候選發現後再判定。只讀不執行。
- **滲透測試**：在 Docker 沙箱裡從外部測試執行中的網頁應用，並實際執行 PoC 驗證。

不需要帳號，掃描紀錄存在本機的 `~/.openhack`。

查閱時（2026-12-25）GitHub 約 5.9k stars，主要語言 TypeScript，滲透測試引擎是 Python。最新 release 為 v2.1.1（2026-12-18）。

## 核心功能／特色

依 README：

- **原始碼掃描流程**：建立程式碼地圖 → 分派審查任務 → 質疑候選發現 → 判定證據。確認的發現會附 PoC，但 OpenHack 不會執行它。
- **滲透測試流程**：測試 → 審查去重 → 由另一個 agent 依步驟重現 → 撰寫並執行 PoC。PoC 要跑兩次：正常執行必須成功，對照組（送合法請求）必須失敗，兩者都通過才列為發現。
- **授權確認**：沒填授權人並確認就不會開始；目標或範圍改變時要重新確認。
- **流量標記**：請求帶 `X-OpenHack-Engagement: <ID>` 標頭，方便被測方辨識與封鎖。
- **預算上限**：原始碼掃描預設最多 50 美元，滲透測試可設時間與金額上限。模型沒有公開價格時，金額上限不會生效。
- **CI 可用**：`openhack scan . --json --fail-on high`，有符合嚴重度的已驗證發現時結束碼為 2。滲透測試只能從儀表板啟動。
- **模型**：原始碼掃描支援 OpenAI、Anthropic、OpenRouter 等 API、OpenAI 相容端點（含本機 vLLM、Ollama、LM Studio），也能用 Codex 或 Claude Code 訂閱。**滲透測試不支援 Anthropic API，也不能用 Codex／Claude Code 訂閱**，要用 OpenAI、Morph、Silk Compute 或 OpenAI 相容端點。

## 技術架構或運作原理

滲透測試用三個容器：

| 容器 | 作用 | 權限 |
|---|---|---|
| agent 沙箱 | 執行模型下的指令（curl、ffuf、sqlmap、瀏覽器等） | 非特權使用者、唯讀檔案系統、無 capabilities、不掛載主機目錄 |
| 出口代理 | 沙箱唯一的對外出口，只放行範圍內的主機 | — |
| 引擎（runner） | 編排流程，建立並操作另外兩個容器 | **掛載主機的 Docker socket** |

## 安裝與使用方式

支援 macOS 與 Linux（x64／ARM64，需 glibc）。Windows 版尚未發佈。滲透測試另外需要 Docker。

```bash
curl -fsSL https://install.openhack.com | sh
openhack                          # 開啟儀表板 http://127.0.0.1:6969

openhack scan /path/to/project    # 掃描原始碼
openhack scan . --claude-code     # 用 Claude Code 訂閱掃描
```

安裝腳本已讀完，線上版與倉庫裡的 `install.sh` 相同：從 GitHub release 下載執行檔，比對 SHA-256 後放到 `~/.local/bin`。不用 sudo，不改 shell 設定檔，也不會自動安裝 Docker。

## 適用情境

- 開發團隊在正式委外測試前，先自己掃一輪程式碼
- 對自己的 staging 網頁應用做有 PoC 佐證的滲透測試
- 在 CI 依嚴重度擋下有問題的版本

## 授權與成本

- **授權**：AGPL-3.0-only。修改後以網路服務提供時要公開原始碼。v2.0.0 與更早的 MIT 版本維持 MIT。
- **成本**：開源版免費，只付模型費用。引擎文件舉例：對一個小型靶機測 12 分鐘，全程約 20 分鐘、約 2 美元。商業影響評估、自動修復、Slack 整合在 Pro 版。

## 限制與注意事項

- ⚠️ **雙重用途**：滲透測試會實際攻擊目標，只能用在自己擁有或取得書面授權的系統。授權確認只是使用者自己填的欄位，工具無法查證。
- ⚠️ **可能改動目標資料**：預設禁止破壞性測試，程式也會用規則擋掉 `DROP TABLE`、`rm -rf /` 這類指令，但官方說這不是技術上的保證。不要對正式環境跑。
- ⚠️ **引擎容器握有 Docker socket**：等同主機 root 權限。模型下的指令是在另一個沒有 socket 的沙箱執行，但仍建議在專用 VM 跑。
- **測試帳密可能外洩到發現內容**：[issue #110](https://github.com/openhackai/OpenHack/issues/110) 回報，滲透測試的發現證據會原樣帶出測試帳號密碼；[#123](https://github.com/openhackai/OpenHack/issues/123) 回報少於 4 個字元的密碼不會被遮蔽。查閱時兩者都未關閉。請用可拋棄的測試帳號，分享報告前先檢查。
- **程式碼會送給模型供應商**：只有接本機模型才不會外傳。敏感路徑先加進 `.openhackignore`。
- **API key 以明文儲存**：放在 `~/.openhack/credentials.json`，只限制檔案權限。改用環境變數可避免存檔。
- **遙測預設開啟**：安裝與更新時各送一次版本、作業系統、處理器與隨機 ID，不含專案資料（已對照原始碼）。設 `OPENHACK_TELEMETRY=0` 或 `DO_NOT_TRACK=1` 可關閉。
- **流量標記有漏洞**：用 raw socket 手動建立的 HTTPS 請求不會帶標頭。HTTPS 的速率限制也只按連線計算，不是按請求。
- **首次安裝只比對 checksum**：checksum 與執行檔在同一個 release，擋不住 release 本身被入侵。之後用 `openhack update` 更新才會另外驗證簽章。
- **還不穩定**：issue 裡有 [rootless Docker 無法執行](https://github.com/openhackai/OpenHack/issues/112)、[部分 OpenAI 模型一開始就失敗](https://github.com/openhackai/OpenHack/issues/80)、[Claude Code 掃描用量偏高](https://github.com/openhackai/OpenHack/issues/84)等回報。

### 跑分

官網自報的 PentestBench 結果（17 個靶機、761 個已知漏洞，只給網址，2026-12-18 更新）：

| 模型 | OpenHack | ARTEX | Strix |
|---|---|---|---|
| GPT-6-Sol | 27.7% | 17.3% | 17.2% |
| Ergo | 33.1% | 22.7% | 17.3% |

這是廠商自己跑的，由一個 AI 評分，OpenHack 每個靶機只跑一次。最好的成績也漏掉約三分之二的漏洞，不能取代人工滲透測試。

## 第三方介紹

AI 郵報的中文文章（2026-12-23）整理了架構、授權流程與隔離環境的操作建議，適合入門。文中稱標頭「無法繞過」，但引擎文件明說有上述例外，改程式碼也能移除。

## 相關工具

- [Shannon](./Shannon.md)：同樣只報有 PoC 的漏洞，但要有原始碼（白箱），有現成的 GitHub Action
- [ARTEX](./ARTEX.md)：多 agent 自主滲透測試平台，原作者已下架
- [Decepticon](./Decepticon.md)：完整 kill chain 的紅隊 agent，範圍大很多
- [open-kritt](./open-kritt.md)、[Cloudflare Security Audit Skill](./Cloudflare-Security-Audit-Skill.md)：只需要審查原始碼時的選擇

## 資料來源

- https://github.com/openhackai/OpenHack
- https://github.com/openhackai/OpenHack/blob/main/src/harnesses/pentest/engine/README.md
- https://openhack.com/benchmarks
- https://www.aiposthub.com/openhack-autonomous-pentesting-ai-agent-harness-guide/
