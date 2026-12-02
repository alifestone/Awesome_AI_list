# cariddi

- **分類**：資安 / 程式碼漏洞研究 / 弱點掃描（網站爬蟲與被動偵察：端點、密鑰、錯誤訊息、敏感檔案）
- **連結**：https://github.com/edoardottt/cariddi

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：cariddi 是 edoardottt 個人維護的 Go 命令列工具，GitHub 簡介為「Take a list of domains, crawl urls and scan for endpoints, secrets, api keys, file extensions, tokens and more」。它本身**不是 AI 工具**，收錄是因為它常被放進 bug bounty 偵察流程，也適合當 AI 滲透測試 agent 呼叫的外部工具。

## 概述

cariddi 從 stdin 讀一串 URL，用 [go-colly](http://go-colly.org/) 爬過整個網站，一邊爬一邊用正規表示式找值得注意的東西：API key、token 等密鑰，帶可疑參數的端點，網頁裡的錯誤訊息與資訊洩漏，以及備份檔、設定檔等「多汁」的副檔名。輸出可以是純文字、TXT、HTML 報表或 JSON，方便接到其他工具。

README 致謝的規則來源包括 gitleaks 的密鑰設定、ProjectDiscovery 的 nuclei-templates（`file/keys`）、tomnomnom 的 gf 範例與 RegexPassive。

查閱時（2026-12-02）GitHub 顯示約 3.97k stars、370 forks；專案 2021-04 建立，最新版本 **v1.4.6（2026-03-29）**，最近一次 push 為 2026-11-26，仍在維護。

## 核心功能／特色

- **爬蟲**：可設並行數（`-c`，預設 20）、延遲（`-d`）、逾時（`-t`）、最大深度（`-md`）、快取（`-cache`）；`-intensive` 連同子網域（`*.target.com`）一起爬
- **獵取模式**（可組合）：
  - `-s` 密鑰（可用 `-sf` 加自訂 regex）
  - `-e` 可疑端點參數（可用 `-ef` 加自訂參數）
  - `-err` 網頁錯誤訊息
  - `-info` 網頁裡其他有用資訊
  - `-ext 1~7` 敏感副檔名，1 最敏感、7 最寬鬆
- **過濾**：`-i` / `-it` 忽略含特定字詞的 URL；`-ie` 忽略副檔名（預設已略過圖片、影音、字型）
- **請求設定**：自訂標頭（`-headers`、`-headersfile`，可帶 Cookie 爬登入後頁面）、自訂或隨機 User-Agent、HTTP／SOCKS5 代理
- **輸出**：`-plain`、`-ot`（TXT）、`-oh`（HTML）、`-json`、`-sr`（保存 HTTP 回應）、`-debug`

## 安裝與使用方式

```bash
# 任一種
brew install cariddi
sudo snap install cariddi
pacman -Syu cariddi
nix-shell -p cariddi
go install -v github.com/edoardottt/cariddi/cmd/cariddi@latest   # 需 Go >= 1.24
```

```bash
# 單一目標（請用自己擁有或已授權的網站）
echo https://example.com/ | cariddi

# 多個目標：找密鑰與端點，輸出 JSON
cat urls.txt | cariddi -s -e -json

# 降低對目標的負擔：每頁間隔 2 秒、並行 5、最多 3 層
cat urls.txt | cariddi -d 2 -c 5 -md 3

# 經過 Burp Suite 代理（需讓系統信任 Burp 的 CA 憑證，README 有步驟）
cat urls.txt | cariddi -proxy http://127.0.0.1:8080
```

作者提供測試頁 `https://edoardottt.github.io/cariddi-test/`，可以先拿來看各模式的輸出。

## 適用情境

- 授權 bug bounty 或滲透測試的偵察階段：快速找出前端 JS 裡外洩的 API key、隱藏端點與備份檔
- 對自家網站做外部視角的洩漏檢查：上線前確認沒有把密鑰、除錯訊息、`.bak`／`.env` 之類的檔案暴露出去
- 當 AI 滲透測試 agent（如 PentestCode、CyberStrikeAI）或自己寫的 agent 呼叫的偵察工具，用 `-json` / `-plain` 讓輸出好解析
- 接在子網域列舉工具後面，再把結果交給 Nuclei 做弱點驗證

## 授權與成本

- **授權**：GPL-3.0。
- **成本**：免費，本機執行，不需要 API key。

## 限制與注意事項

- **雙重用途**：它會主動爬取並發送大量請求，**只能用在你擁有或取得書面授權的網站**；bug bounty 也要先確認專案允許自動化爬蟲，並遵守速率限制。
- **規則式比對，誤報不少**：密鑰與端點都是 regex 比對，找到的「密鑰」需要人工確認是否有效、是否本來就是公開的前端 key。
- **只看爬得到的內容**：沒有執行 JavaScript 的瀏覽器引擎，SPA 動態載入的路由可能爬不到；需要登入的頁面要自己帶 Cookie／標頭。
- **預設並行 20**：對小網站可能太兇，正式使用建議調低 `-c` 並加 `-d`。
- Windows 版編譯後的執行檔只能在 cariddi 資料夾內執行（README 註明）。

## 相關工具

- [Nuclei](./Nuclei.md)：拿 cariddi 找到的端點做模板式弱點驗證
- [PentestCode](./PentestCode.md)、[CyberStrikeAI](./CyberStrikeAI.md)：能執行命令列工具的 AI 滲透測試 agent，可把 cariddi 當偵察工具使用
- [Claude-BugHunter](./Claude-BugHunter.md)：bug bounty 流程的 skill 組，偵察階段可搭配

## 資料來源

- https://github.com/edoardottt/cariddi （README、release 頁、GitHub API，2026-12-02 查閱）
