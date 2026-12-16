# Shannon

- **分類**：資安 / 滲透測試
- **連結**：https://github.com/KeygraphHQ/shannon
- **官網**：https://keygraph.io/

## 原清單說明

原清單只列 GitHub 與官網連結，沒有說明。

> **查證結果**：Keygraph 公司開發的開源 AI 滲透測試 agent，自述為「an autonomous, AI pentester for web applications and APIs」。名稱取自資訊理論之父 Claude Shannon。

## 概述

Shannon 是白箱（需要原始碼）的網頁應用與 API 自主滲透測試工具：先讀目標的原始碼找出可能的攻擊路徑，再用瀏覽器自動化與命令列工具對**正在執行的應用**實際發動攻擊，只有成功做出 PoC 的漏洞才會寫進報告（「No exploit, no report」）。

定位是把滲透測試「左移」到開發流程：在 staging 環境、每次發版或 PR 時自動跑，而不是一年一次的人工測試；官方明說它不取代人類滲透測試人員。

查閱時（2026-12）GitHub 約 54k stars，最新版 v3.7.0（2026-12-02），以 npm 套件 `@keygraph/shannon` 發布。

## 核心功能／特色

依 README：

- **只報可利用的漏洞**：每個發現都要有可重現的 PoC，做不出來的假設直接丟棄，減少掃描器雜訊
- **程式碼分析**：先整理架構、信任邊界、介面、資料流與高風險資產，再把可信的攻擊路徑交給實際攻擊的 agent
- **涵蓋範圍**：Injection、XSS、SSRF、身分驗證失效、授權失效（偏 OWASP 類型）
- **需登入的測試**：可設定帳密、登入流程、TOTP、Email 驗證、重點範圍與交戰規則（rules of engagement）
- **可續跑**：中斷的掃描可從工作區接續，不重做已完成的部分
- **CI/CD**：官方 GitHub Action 與 GitLab CI/CD 元件，可依「已實際利用」的嚴重度門檻讓 pipeline 失敗
- **報告**：PDF、Markdown、JSON，以及 SARIF 2.1.0（可上傳到 GitHub code scanning）
- **BYOK、不綁供應商**：Anthropic、OpenAI、xAI、AWS Bedrock、OpenAI 相容 API 與 LLM gateway，以及 Ollama／vLLM／LM Studio 本機模型；也支援用 Claude Pro/Max 或 ChatGPT Plus/Pro 訂閱
- **資料不經 Keygraph**：在自己的機器上跑，結果存本機，模型請求直接送往你設定的端點

## 技術架構或運作原理

1. **偵查與漏洞分析**：探索執行中的應用，把執行時行為對回原始碼，由 Injection、XSS、SSRF、Authentication、Authorization 各自的專門 agent 分析
2. **Agentic 程式碼安全分析**：平行從原始碼找 SAST 候選
3. **發現整合**：合併兩路候選、去重，排成攻擊佇列
4. **攻擊 agent**：對執行中的應用實際嘗試 PoC
5. **驗證**：證明不了的全部丟掉
6. **報告**：附證據的 PDF／Markdown，以及 JSON 與 SARIF

實作細節：

- TypeScript monorepo（pnpm + turbo），工作流程用 Temporal 編排（docker compose 起一個 Temporal dev server，埠只綁 `127.0.0.1`）
- 每次掃描在一次性的 Docker worker 容器中執行（Chainguard Wolfi 基底、非 root 使用者），目標 repo 以唯讀方式掛載
- 瀏覽器操作用 Playwright CLI，agent harness 用 Pi

## 安裝與使用方式

需求：Docker、Node.js 22+、LLM 憑證。

```bash
# 互動式設定憑證
npx @keygraph/shannon@latest setup

# 對有原始碼的目標跑一次滲透測試
npx @keygraph/shannon@latest start \
  -u https://your-staging-app.example \
  -r /path/to/your/repo
```

也可以直接跑 `npx @keygraph/shannon@latest`，用互動式啟動器帶完設定與第一次測試。

GitHub Actions：

```yaml
- uses: KeygraphHQ/shannon-action@v1
  with:
    url: https://staging.example.com
    api-key: ${{ secrets.SHANNON_AI_API_KEY }}
    fail-on-severity: high
    upload-sarif: true
```

## 適用情境

- 對自家網頁應用與 API，在 staging／開發環境做有原始碼輔助的滲透測試
- 在 CI 中對每次發版或 PR 跑「有實證」的資安測試，並當成發版門檻
- 用 vibe coding 快速做出的應用，上線前做一次攻擊驗證
- 小團隊沒有常態滲透測試預算時，補上大量內部應用的覆蓋

## 授權與成本

- **授權**：AGPL-3.0。改過的版本若以網路服務提供，也必須公開原始碼；需要其他授權條件可向 Keygraph 購買商業授權。目前不接受外部程式碼貢獻。
- **成本**：開源版免費，只付自己的模型費用。官方說完整一次約 1～1.5 小時，API 費用視模型與應用複雜度而定。
- **商業版**：Pro（雲端託管，每位活躍開發者每月 50 美元）、Enterprise（自架／離線，報價制）；美國 501(c)(3) 非營利組織與 20 人以下的種子輪／A 輪前新創可免費用 Pro。黑箱測試（不需原始碼）、SCA 與密鑰掃描、發現管理、自動修補 PR、Jira 整合等只在商業版。

## 限制與注意事項

- ⚠️ **會實際攻擊**：不是被動掃描器，會建立使用者、送出表單、改動資料、觸發對外請求。只能用在自己擁有或有書面授權的系統，官方明確要求**不要對正式環境執行**，請用可拋棄資料的 staging／本機環境。
- **原始碼會送給 LLM**：模型請求會帶著原始碼與應用內容送到你設定的供應商；要完全不出內網就得用本機模型（但效果會較差）。
- **模型拒答**：Anthropic 與 OpenAI 對資安工作負載有即時防護，可能在掃描中途中斷，第一次跑之前要先完成供應商的資安研究者驗證；xAI 模型目前會拒絕，官方列為不支援。
- **只做白箱**：開源版需要目標的原始碼；沒有原始碼的黑箱測試只在商業版。
- **覆蓋範圍有限**：只針對上述五類漏洞，相依套件、設定、政策類問題不在範圍內。
- **報告仍需人工審查**：LLM 產生的報告可能有證據不足或錯誤的細節。
- **不要掃不可信的 codebase**：讀原始碼的 AI 工具可能被其中的提示注入影響。
- 與 XBOW、Aikido 的比較（Photoview 2.4.0）為官方自行跑的結果，非第三方評測。

## 相關工具

- [Pentest Swarm AI](./Pentest-Swarm-AI.md)：同樣只報已驗證攻擊鏈的網頁／API 自主滲透測試，偏黑箱，也有 GitHub Action 與 SARIF
- [Cloudflare Security Audit Skill](./Cloudflare-Security-Audit-Skill.md)、[open-kritt](./open-kritt.md)：純程式碼審查，不對執行中的應用發動攻擊
- [Claude-BugHunter](./Claude-BugHunter.md)、[Pentest Copilot](./Pentest-Copilot.md)：其他 AI 輔助滲透測試工具
- [Playwright](../08-瀏覽器自動化/Playwright.md)：Shannon 用 Playwright CLI 操作瀏覽器

## 資料來源

- https://github.com/KeygraphHQ/shannon
- https://github.com/KeygraphHQ/shannon/blob/main/docs/coverage-roadmap.md
- https://www.npmjs.com/package/@keygraph/shannon
- https://keygraph.io/
