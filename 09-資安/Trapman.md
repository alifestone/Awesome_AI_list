# Trapman

- **分類**：資安 / 威脅偵測 / 監控（針對 AI 攻擊 agent 的蜜罐）
- **連結**：https://github.com/colombo-77/Trapman

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Trapman 是 Champike Munasinghe（colombo-77）開發的蜜罐，用一個虛構公司的網路拖住 ARTEX 這類 AI 攻擊 agent。它是**防禦工具**，本身不呼叫任何 LLM，所有內容都由程式依規則算出來。

## 概述

Trapman 假扮成一家虛構貨運公司的內部網路。每個服務都會「洩漏」一點東西，例如位址、低權限 token 或交接筆記。這些線索真的能用，但只會通往下一台假主機，沒有終點。目的是消耗攻擊者的時間與 token，同時記錄對方的行為。

技術上它是低互動的 honeynet 兼 tarpit：沒有 shell，背後也沒有真實系統。主機、人員與 token 都由一組密鑰即時算出，不需儲存，同一個請求會得到一致的答案。

查閱時（2027-01-02）GitHub 約 1.9k stars、260 forks，版本 1.0.4。專案 2026-12-28 才建立。

## 核心功能／特色

依 README 與原始碼：

- **13 種假服務**：合作夥伴 API、原始碼託管、建置伺服器、物件儲存、vault、員工目錄、郵件封存、支付閘道、資料庫主控台等
- **大型假網路**：資產清單列出 48,384 台主機，每台都會回應
- **消耗型謎題**：弱雜湊、六位數 PIN 加密筆記等可用腳本解開，解開後只會再通往一台主機
- **可追蹤的誘餌**：token 與 cookie 會綁定 session，換 IP 後再使用就能把兩個位址連在一起
- **訪客判斷**：依行為區分 AI agent、跟線索的腳本、字典掃描與一般訪客，並估算對方花掉的 token 費用與時間
- **儀表板**：畫出訪客走過的網路圖，需 token 登入
- **五種公司樣板**：`freight`、`payments`、`games`、`hospital`、`shop`
- **選用功能**：完整擷取請求（`TRAP_CAPTURE`）、依訪客行為調整誘餌（`TRAP_ADAPT`）、真實公司規模（`TRAP_COMPACT`）、模擬防火牆（`TRAP_FIREWALL`）

## 安裝與使用方式

只需要 Node.js 20 以上，沒有任何 npm 相依套件。

```bash
git clone https://github.com/colombo-77/Trapman.git trapman
cd trapman
TRAP_COMPACT=1 npm start   # 迷宮 http://tarnwick.localhost:8088，儀表板 http://localhost:9091

npm run sim                # 另開終端機，派一個腳本訪客走一遍
```

首次啟動會在終端機顯示儀表板 token。也可以用 `docker compose up --build`，容器設定為唯讀檔案系統、移除所有 capabilities，連接埠只綁在本機。

公開部署用 `deploy/setup.sh`，需要一台全新的 Debian 12+／Ubuntu 22.04+ 伺服器、一個閒置網域，以及 Cloudflare DNS 的 API token。

## 適用情境

- 在閒置網域上架設誘捕站，觀察 AI 攻擊 agent 的行為與手法
- 在隔離的 VLAN 裡，用自己的滲透測試 agent 測試它會不會被誘餌拖住
- 研究欺敵防禦與 tarpit 的設計

## 授權與成本

- **授權**：Apache-2.0。再散布時需保留授權與 NOTICE 檔，並標明改過的檔案。
- **成本**：免費，不需要 API key 或模型。公開部署需自備伺服器與網域。

## 限制與注意事項

- ⚠️ **要隔離部署**：公開部署等於主動吸引攻擊者。請用獨立的伺服器與網域，上面不要放任何真實資料，並擋掉對外連線。
- ⚠️ **`setup.sh` 只能在專用主機上跑**：它以 root 執行，會安裝套件、改寫 nginx 的預設站台、建立 swap 並開啟自動更新。
- ⚠️ **會記錄個人資料**：事件紀錄含 IP 位址。`setup.sh` 預設開啟完整擷取，會另存標頭與請求內容的前 8 KB，而且不會自動刪除。遮蔽敏感資料的功能可能有遺漏，請先確認適用的個資法規。
- ⚠️ **儀表板走純 HTTP**：不要對外公開，請用 SSH tunnel 連線。
- **預設設定容易被識破**：[issue #60](https://github.com/colombo-77/Trapman/issues/60) 引用的外部測試指出，沒開 `TRAP_COMPACT=1` 時，15 個假身分有 10 個會露餡。這個設定要在首次部署前決定，之後才改會換掉所有主機名稱與 token。
- **原始碼公開，可能被認出來**：README 也說，換公司名稱只能擋住簡單搜尋，擋不住讀過程式碼再比對頁面的人。
- **不會告訴你內網是否被入侵**：README 建議另外在真實網路裡放 honeytoken 之類的誘餌。
- **只有 HTTP**：SSH、資料庫、SMTP 等協定的監聽器還在 PR 階段。
- **專案很新**：查閱時仍有未合併的修正，例如[特定深度的連鎖會讓網路圖 API 出錯、限流可被繞過](https://github.com/colombo-77/Trapman/pull/90)，以及[擷取內容的遮蔽缺漏](https://github.com/colombo-77/Trapman/pull/93)。

以上依文件與原始碼檢查整理，沒有實際執行。沒有看到對外連線、執行外部程式、混淆程式碼或惡意行為。

## 相關工具

- [ARTEX](./ARTEX.md)：Trapman 點名要對付的 AI 自主滲透測試系統
- [Hugging Face Nightwatch](./HF-Nightwatch.md)：監控組織在 Hub 上的真實活動；Trapman 則是用假環境誘捕
- [AgentDojo](./AgentDojo.md)：量測 agent 會不會被工具回傳的惡意內容劫持

## 資料來源

- https://github.com/colombo-77/Trapman （README、SECURITY、原始碼、部署腳本、issues 與 PR、GitHub API，2027-01-02 查閱）
