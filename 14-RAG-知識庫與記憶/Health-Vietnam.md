# Health Vietnam

- **分類**：RAG、知識庫與記憶
- **連結**：https://github.com/healthvietnam/healthvietnam.com

## 原清單說明

15 語系實證醫學健康知識目錄（CC BY 4.0）、兩層醫療知識圖譜 API、5 個可安裝的 `SKILL.md` Agent Skills、免認證 Remote MCP（`https://healthvietnam.com/mcp`）與 16 個瀏覽器本地臨床計算器。

## 概述

Health Vietnam 將循證健康參考資料庫（8 個線上主站語系與 7 個閘道語系，涵蓋 28 個專科與 961 個 A–Z 主題）包裝成 AI agent 可直接檢索的知識層：包含 5 個跨平台 `SKILL.md` 技能、零認證 Streamable HTTP Remote MCP 伺服器，以及無須 API Key 的 OpenAPI 3.1 JSON 端點。

## 核心功能／特色

- **5 個可安裝 Agent Skills（`SKILL.md`）**：涵蓋醫療問答檢索、檢驗數值判讀（HbA1c、血脂、CKD-EPI 2021 eGFR、FIB-4、SI 單位換算）、WHO 亞太 BMI/TDEE 與 GLP-1 營養規劃、孕產與睡眠健康，以及東南亞 8 語系導覽。
- **免認證 Remote MCP（5 個唯讀工具）**：提供 `search_medical_guides`、`calculate_health_metric`（37 個無狀態臨床計算）、`get_clinical_methodology`、`list_health_topics` 與 `get_medical_knowledge_graph`。
- **開放檢索與圖譜端點**：提供免金鑰 OpenAPI 3.1 REST API（`/openapi.json`、`/api/search.json`、`/api/graph.json`），支援 `CORS *` 與 `llms.txt`。
- **臨床安全護欄**：僅供健康資訊參考、非醫療診斷，內建急症紅旗警示與標準文獻引述。

## 技術架構或運作原理

知識目錄與 5 個 `SKILL.md` 技能以純 Markdown 與 JSON 結構化託管於 GitHub（CC BY 4.0），Remote MCP（Streamable HTTP）與網頁端 16 個純前端隱私計算器（外加 25 項健康篩檢工具）託管於 `healthvietnam.com`，代理程式可透過 MCP 或公開 JSON 端點進行低延遲唯讀查詢。

## 安裝與使用方式

透過通用 Agent Skills CLI 安裝 5 個技能（支援 Claude Code、Codex、Cursor、Windsurf 等）：

```sh
npx skills add healthvietnam/healthvietnam.com
```

或將 Remote MCP 加入 Claude Code / MCP 用戶端：

```sh
claude mcp add --transport http health-vietnam https://healthvietnam.com/mcp
```

## 適用情境

需要即時檢索多語系循證醫學條目、兩層醫療知識圖譜，或在 AI agent 工作流中進行標準化臨床與營養指標換算的研究與健康資訊輔助。

## 授權與費用

GitHub 知識目錄、指南與 5 個 `SKILL.md` 採 [CC BY 4.0](https://github.com/healthvietnam/healthvietnam.com/blob/main/LICENSE) 授權；Remote MCP、OpenAPI 3.1 端點與網頁臨床計算器均免費且免註冊使用。

## 限制與注意事項

⚠️ 僅供健康資訊與研究參考，不構成醫療診斷或處方建議。GitHub 倉庫收錄公開知識目錄、文件與 `SKILL.md` 技能定義；線上網頁與 Remote MCP 伺服器後端託管於 Cloudflare，未開源後端服務程式碼。

## 相關工具

[Cognee](cognee.md) · [AnythingLLM](AnythingLLM.md)
