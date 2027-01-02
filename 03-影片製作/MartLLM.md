# MartLLM

- **分類**：影片製作 / AI 影片生成
- **連結**：https://martllm.com/?ref=agent:awesome-ai-list
- **MCP server**：`https://api.martllm.com/mcp/connect`（登入）、`https://api.martllm.com/mcp/public`（免帳號，只查價）
- **Claude 外掛**：https://github.com/AL-Global-Org/martllm-claude-plugin（MIT）

## 原清單說明

模型市集：一個帳號、一份預付餘額，就能用 API 或 MCP 呼叫影片、圖片、音樂、語音與文字模型。

> **說明**：由 MartLLM 團隊提交。服務本身是商業服務，不是開源專案；Claude 外掛的 repo 是 MIT 授權。下列數字均於 2026-12-31 從官方 API 與文件讀取。

## 概述

MartLLM 是 AI 模型市集，請求由第三方 provider 執行。2026-12-31 的公開模型列表（`GET https://api.martllm.com/v1/models?type=video|image|music|speech`，不需 key）中有 577 個影片、287 個圖片、82 個音樂與 42 個語音模型列。API 與 OpenAI、Anthropic 的格式相容，所以既有的 SDK 只要換 base URL 與 key 就能用。

對 agent 來說，它的 MCP server 讓 Claude、ChatGPT、Cursor 等 client 不必寫 HTTP 呼叫就能列模型、先報價、生成與編輯圖片、生成影片並查餘額。

## 核心功能／特色

- **先報價再生成**：`quote` 工具回傳一個請求的價格，並把參數改成該模型實際用的名稱（例如把 `duration` 改成 `duration_seconds`），不會生成任何東西，也不扣錢。
- **免帳號查價 MCP**：`/mcp/public` 只有 `list_models`、`get_model`、`quote` 三個唯讀工具，不需帳號、不能花錢。
- **登入式 connector**：在 Claude、ChatGPT 或 Cursor 加入 `/mcp/connect` 為自訂 connector，於瀏覽器登入後按 Allow，不需複製 key。
- **Claude 外掛**：MIT 授權，含 `martllm` 與 `martllm-prices` 兩個 MCP server、一個總 skill 與十個任務 skill（圖片、改圖、影片、音樂、語音、3D、影片廣告、聊天、文字工具、選模型），以及 `/martllm:balance` 指令。
- **角色與常用模型**：可用 `save_kit` 存角色圖（例如「把這存成我的角色 Mia」），之後在別的對話或同帳號的其他 app 裡沿用；`save_usual_models` 記住預設的圖片與影片模型。

## 技術架構或運作原理

- MCP client 透過 Streamable HTTP 連到 `https://api.martllm.com/mcp`（API key）或 `/mcp/connect`（OAuth 登入）。
- 工具呼叫與同一個 API 請求的計費、限額與拒絕方式完全相同；花錢的工具會在描述中註明，並標成非唯讀。
- 影片等較久的工作以 job 方式執行，agent 可以等待並取回檔案。
- 已列在官方 MCP Registry（`com.martllm/mcp`），Glama 上也有它的工具與可用性評分。

## 安裝與使用方式

1. **只查價**：`claude mcp add --transport http martllm-prices https://api.martllm.com/mcp/public`
2. **Claude Code 外掛**：`claude plugin install martllm --marketplace AL-Global-Org/martllm-claude-plugin`，第一次使用時在開啟的瀏覽器按 **Connect**。
3. **Claude app／ChatGPT／Cursor**：加入 `https://api.martllm.com/mcp/connect` 為自訂 connector 並登入。
4. 在對話中直接說，例如「做一支 5 秒的影片：沙灘上的玻璃瓶」：agent 會先報價、再開始生成並等待檔案。

## 適用情境

- 想在 Claude Code 或 Claude app 裡直接生成影片、商品圖、配音或音樂，不想分別申請各家模型的帳號。
- 想在生成前讓 agent 先比價、確認花費。
- 用一份餘額與每個 key 的花費上限，管理多個 agent 或團隊成員的用量。

## 授權與成本

- **授權**：商業服務；Claude 外掛 repo 為 MIT。
- **成本**：預付餘額，最低儲值 $5，餘額不會過期；失敗的請求與 job 不收費。官方價格頁寫明：除了顯示的價格外不另加費用，儲值時有 5.5% + $0.50 的付款處理費（價格頁標示 2026-12-20 讀取）。每個 key 可設花費上限與每日上限。
- 沒有免費生成額度；免費的只有查價與看模型。

## 限制與注意事項

- 需要網路與 MartLLM 帳號才能生成；免帳號的 `/mcp/public` 只能查價。
- 請求由第三方 provider 執行，provider 會依自己的條款收到請求內容；敏感素材使用前請先讀官方的隱私說明。
- 各模型支援的長度、畫面比例與參數不同，以 `get_model` 或 `quote` 的回傳為準。
- 生成結果每次可能不同，商用前請自行確認素材、音樂與肖像的權利。

## 相關工具

- [Higgsfield MCP](Higgsfield-MCP.md)：同樣透過 MCP 讓 Claude 呼叫多個圖像與影片模型
- [BeatDesign](BeatDesign.md)：本機畫布＋時間軸的生成與剪輯工作台
- [OpenMontage](OpenMontage.md)：開源的整套影片製作 agent

## 資料來源

- https://martllm.com/docs/mcp （MCP server、connector、免 key 查價工具、`save_kit`）
- https://github.com/AL-Global-Org/martllm-claude-plugin （Claude 外掛內容與安裝方式）
- https://martllm.com/llm-api-pricing （儲值與付款處理費）
- https://api.martllm.com/v1/models?type=video （公開模型列表，2026-12-31 讀取）
