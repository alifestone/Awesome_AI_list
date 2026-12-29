# XSStrike

- **分類**：資安 / 程式碼漏洞研究 / 弱點掃描（網頁 XSS 掃描）
- **連結**：https://github.com/s0md3v/XSStrike （文件：https://github.com/s0md3v/XSStrike/wiki ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：XSStrike 是 Somdev Sangwan（s0md3v）維護的 Python 命令列工具，專門找跨站腳本（XSS）漏洞。它本身**不是 AI 工具**，README 說的「intelligent payload generator」是規則式產生器。收錄是因為它是知名的 XSS 專用掃描器，也能當 AI 滲透測試 agent 呼叫的外部工具。

## 概述

XSStrike 先送一個無害字串，看它出現在回應的哪個位置（HTML 內文、屬性、註解或 script），再測試哪些字元會被過濾，最後依位置組出 payload。它不是拿固定清單逐一嘗試。

查閱時（2026-12-29）GitHub 約 15.4k stars、2.1k forks。專案 2017-06 建立，最新 release 為 3.1.6（2025-03-17），主分支最後一次 commit 是 2025-04-26。

## 核心功能／特色

依 README、wiki 與原始碼：

- **反射型 XSS**：分析 GET、POST、JSON 參數或 URL 路徑，每個 payload 附 Efficiency 與 Confidence 分數
- **DOM XSS**：用正規表示式標出頁面內嵌 script 裡可疑的 source 與 sink，需要人工判讀
- **爬站模式**（`--crawl`）：多執行緒爬同網域頁面，測試找到的表單與參數
- **WAF 偵測**：以 66 組特徵辨識目標前面的 WAF
- **過時 JS 函式庫檢查**：爬站時比對 34 個常見函式庫的已知漏洞
- **盲打 XSS**（`--blind`）：需先在 `core/config.py` 填自己的接收端 payload，預設為空
- **其他**：從檔案載入 payload（`-f`）、WAF／過濾器 fuzzing（`--fuzzer`）、自訂標頭、延遲、代理、記錄檔

## 安裝與使用方式

需要 Python 3，相依套件為 `tld`、`fuzzywuzzy`、`requests`。README 的指令帶 `--break-system-packages`，會裝進系統 Python，建議改用虛擬環境：

```bash
git clone https://github.com/s0md3v/XSStrike
cd XSStrike
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 測單一頁面的參數（換成自己的測試站）
python xsstrike.py -u "http://localhost:8080/search?q=test"

# 爬站並測試表單，放慢速度
python xsstrike.py -u "http://localhost:8080/" --crawl -l 2 -t 2 -d 1
```

## 適用情境

- 在授權的滲透測試或 bug bounty 中，檢查參數有沒有反射型 XSS
- 上線前檢查自家表單與搜尋頁的輸出編碼
- 在 DVWA、Juice Shop 等靶場學習不同輸出位置的 XSS 成因

## 授權與成本

- **授權**：GPL-3.0。要嵌入專有軟體，作者在 FAQ 表示可另購授權。
- **成本**：免費，不需要 API key 或模型。

## 限制與注意事項

- ⚠️ **雙重用途**：會主動送出攻擊 payload，**只能用在你擁有或取得書面授權的網站**。
- ⚠️ **爬站模式會送出表單**：找到的表單（含 POST）都會被提交，可能在目標留下測試資料或觸發寄信等動作。請在測試環境跑。
- ⚠️ **內建 payload 清單會引用第三方網域**：`-f default` 裡有幾條會從 `14.rs` 載入外部腳本。若被目標存下來並在別人的瀏覽器執行，內容不受你控制，建議改用自己的清單。
- **維護緩慢**：到查閱時已一年八個月沒有新 commit，仍有約 90 個未關閉的 issue 與 PR，包括[帶 JSON 時崩潰](https://github.com/s0md3v/XSStrike/issues/438)與[讀取 UTF-8 payload 檔出錯](https://github.com/s0md3v/XSStrike/issues/402)。
- **資料庫停在 2019 年**：WAF 特徵與 JS 函式庫漏洞資料自 2019 年春天後沒更新，查相依套件漏洞請用其他工具。
- **發現要自己在瀏覽器驗證**：FAQ 說掃單頁會用瀏覽器引擎確認、「零誤報」，但 3.1.3 版已移除該引擎。現在只比對回應內容，也有[使用者回報誤報](https://github.com/s0md3v/XSStrike/issues/401)。
- **不會執行 JavaScript**：SPA 動態產生的內容與外部 JS 檔裡的 DOM XSS 可能漏掉。
- **文件與程式有落差**：README 與 wiki 提到的隱藏參數探測（`--params`），在目前版本已沒有對應的選項或實作。作者另有專門的 [Arjun](https://github.com/s0md3v/Arjun)。
- **不驗證 TLS 憑證**：所有請求都關閉憑證檢查。帶登入 Cookie 測試時，避免走不信任的網路。
- **會自動裝套件**：缺少 `fuzzywuzzy` 時，啟動就會直接執行 `pip3 install`。先裝好相依套件即可避開。
- **更新建議用 `git pull`**：`--update` 會抓主分支直接覆蓋目前目錄，沒有驗證簽章或版本。

以上依原始碼閱讀整理，沒有實際執行掃描。沒有看到遙測、混淆程式碼或惡意行為。

## 相關工具

- [Nuclei](./Nuclei.md)：模板式弱點掃描，涵蓋各類已知漏洞；XSStrike 只專注 XSS
- [cariddi](./cariddi.md)：先爬出帶參數的端點，再交給 XSStrike 測試
- [Shannon](./Shannon.md)、[OpenHack](./OpenHack.md)：AI 滲透測試 agent，測試範圍不只 XSS，並以 PoC 驗證發現
- [OWASP CVE Lite CLI](./CVE-Lite-CLI.md)：檢查 JS/TS 相依套件漏洞，資料較新

## 資料來源

- https://github.com/s0md3v/XSStrike （README、CHANGELOG、原始碼、issues、GitHub API，2026-12-29 查閱）
- https://github.com/s0md3v/XSStrike/wiki （Usage、FAQ、Compatibility & Dependencies）
