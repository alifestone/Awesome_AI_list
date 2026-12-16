# Decepticon

- **分類**：資安 / 滲透測試
- **連結**：https://github.com/BitterSecurity/Decepticon
- **官網**：https://decepticon.red
- **文件**：https://docs.decepticon.red/en/introduction/overview

## 原清單說明

原清單只列 GitHub、官網、文件與一篇比較文章的連結，沒有說明。

> **查證結果**：Bitter Security 開發的開源自主紅隊 agent，README 自述為「Autonomous Hacking Agent for Red Team」。官網的 GitHub 連結指向舊的 `PurpleAILAB/Decepticon`，現在的倉庫在 `BitterSecurity/Decepticon`。

## 概述

Decepticon 是多 agent 的自主紅隊演練工具。它模擬真實攻擊者走完整條 kill chain，從偵查、取得立足點、後滲透到橫向移動，用 C2 維持存取。官方文件說它「不是傳統的弱點掃描器」，目標是紅隊模擬，不是掃完出報告。

查閱時（2026-12）GitHub 約 17.5k stars，主要語言 Python，最新 release 為 v2.2.2（2026-10-28），倉庫到 2026-12-16 仍有 commit。README 說正在把整個專案改寫成 Rust，也在做桌面 App。

## 核心功能／特色

依 README 與官方文件：

- **16 個專門 agent**：依 kill chain 階段分工，包括編排、偵查、利用、後滲透、漏洞研究、分析，以及 AD、雲端、智慧合約、逆向等領域專家。每個目標開一個新的 context window。
- **Kali 沙箱**：指令在 Kali Linux 容器裡的常駐 tmux session 執行，會偵測互動提示。沙箱在獨立的 Docker 網路上。
- **按需啟動的工作負載**：agent 可以自己啟動 Sliver C2、BloodHound CE、REA／Ghidra 逆向等容器。Havoc、Mythic 列為之後支援。
- **知識與狀態**：PostgreSQL 存演練狀態，Neo4j 存攻擊知識圖，另有 playbook 知識庫。附 Next.js Web 儀表板。
- **交戰規則（RoE）**：文件說每一輪自主迴圈都會檢查 RoE，超出範圍的動作在執行前就擋下。v1.5.2 起目標只接受預設埠的根網址，預設測試時窗為 7 天。
- **MCP**：`decepticon mcp serve` 可以讓 Claude Code、Codex 呼叫 Decepticon 的工具。
- **Blue Cell**：選用的本機防禦監控（Caddy＋Fluent Bit），可以同時看攻擊方與防守方的紀錄。
- **多種模型**：透過 LiteLLM 接 Anthropic、OpenAI、Gemini、DeepSeek、xAI、Mistral、OpenRouter、Nvidia NIM、MiniMax，或本機 Ollama。也可以用 Claude、ChatGPT、Gemini 等訂閱登入。有 eco（預設）、max、test 三種設定。

## 技術架構或運作原理

- 以 LangGraph 與 Deep Agents 建構，LiteLLM 當模型閘道。
- 管理服務在 `decepticon-net`，Kali 沙箱在 `sandbox-net`。只有 Neo4j 同時接兩邊。編排器透過 Docker socket 操作沙箱，不經網路。
- 一個以使用者身分常駐的 `opscontrol` daemon 持有 Docker socket，負責啟停 C2、BloodHound 等工作負載。Linux 上是 systemd user unit，macOS 上是 LaunchAgent。

## 安裝與使用方式

需求：Docker 與 Docker Compose v2（安裝腳本也接受 Podman 4.4+）。支援 macOS、Linux（amd64／arm64），以及 Windows（PowerShell 或 WSL2）。

```bash
# macOS / Linux / WSL2
curl -fsSL https://decepticon.red/install | bash
decepticon onboard   # 互動設定模型與遙測
decepticon

# Windows PowerShell
irm https://decepticon.red/install.ps1 | iex

# 只用 Python 函式庫
pip install decepticon
```

安裝腳本做了這些事（已讀完 bash 版腳本）：

- 從 GitHub release 下載 Go 啟動器到 `~/.local/bin/decepticon`。另下載 docker-compose 與 LiteLLM 設定檔，都和同一個 release 的 checksum 比對。不用 sudo。
- 建立 `~/.decepticon`，在 shell 設定檔加一行 PATH。
- 從 `ghcr.io/bittersecurity/*` 拉容器映像。

接到 Claude Code：

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
```

## 適用情境

- 有書面授權的紅隊演練：AD、雲端、網頁、一般內網目標
- 在隔離的實驗環境研究自主攻擊 agent，同時用 Blue Cell 觀察偵測面
- 打 HTB、Metasploitable 等靶機與 CTF

## 授權與成本

- **授權**：Apache-2.0。內附的第三方工具各自適用原本的授權。
- **成本**：開源版免費，只付模型費用。官網另有付費方案：Free Preview（0 元）、Solo（每月 19 美元，1 人）、Pro（每月 39 美元，3 人、可平行作業），模型費用另計。README 說原本收費的 Web 工作區將改成免費的自架 Docker 映像（「coming soon」）。開源版和付費版各有哪些功能，官方沒有寫清楚。

## 限制與注意事項

- ⚠️ **高度雙重用途**：會實際攻擊目標，部署 C2 implant，做後滲透。官方聲明不得在沒有書面授權的系統或網路上使用。
- ⚠️ **主機權限很大**：能存取 Docker 就等於有主機 root 權限，而這個權限交給一個常駐的 daemon。建議只在專用 VM 或隔離主機上跑。接成 MCP 後，你的 coding agent 也拿得到攻擊工具。
- **安裝驗證不是獨立簽章**：checksum 和執行檔放在同一個 release，擋得住傳輸損壞或 CDN 被竄改，擋不住 release 本身被入侵。設 `DECEPTICON_SKIP_VERIFY=1` 會關掉驗證。
- **遙測**：要自己開，`onboard` 預設會關掉，設 `DO_NOT_TRACK=1` 也會強制關閉。如果開了「research」等級，agent 的推理與執行過的指令會送給 Bitter Security（經 PostHog）。官方自己說用規則遮蔽 IP、憑證等「不等於匿名化」，資料將用來訓練之後的紅隊 agent，目前也不能自己刪除。建議保持關閉。
- **資料會送給 LLM 供應商**：目標資訊、指令輸出都會進模型的 context。
- **範圍管控沒有獨立稽核**：文件沒說明沙箱裡任意 shell 指令怎麼檢查範圍。v1.5.2 起輸入演練名稱和目標網址就自動建立 RoE 與核准，不再有另外一步確認。
- **發版很頻繁，還不穩定**：2026-10 一個月內從 1.5.0 跳到 2.2.2。release notes 列了不少已知問題，例如 `decepticon stop` 可能留下 Web 容器、舊版的作戰計畫需要修復。官方未宣稱原生 Windows／macOS 已完整驗收。文件說自己是「重大重構前的紀錄」，CLI 指令名稱（`onboard` 或 `config`）也和 README 不一致。
- **跑分為自報**：README 說 XBOW validation benchmark 拿到 102/104，官網註明是黑箱測試加上漏洞標籤提示。和其他工具的比較圖用的是各專案自己公布的數字，條件不同，不能直接比。

## 第三方比較

AI Post Hub 的中文文章〈Decepticon、PentestAgent、HexStrike AI 比較〉（2026-12）結論如下：

- Decepticon 功能最完整也最重，適合有隔離環境的專職紅隊。
- PentestAgent 最容易安裝，適合學習。
- HexStrike AI 是 150 多個工具的 MCP server，但維護已停滯、預設驗證薄弱，要小心使用。
- 三者都需要書面授權、隔離環境與人工審查。

這篇文章主要是整理各家 README，沒有實測。文中寫的 star 數（約 11k）和 GitHub 實際數字（約 17.5k）不符，只適合當二手參考。

## 相關工具

- [CyberStrikeAI](./CyberStrikeAI.md)：同樣是附 Web 主控台、內建 C2 的自架 AI 攻擊平台（Go）
- [PentestCode](./PentestCode.md)：終端機裡偏內網與 AD 的多 agent 滲透測試
- [ARES](https://github.com/Mafifrizi/ARES)：偏 AD／雲端、強調範圍強制檢查的紅隊演練平台
- [Shannon](./Shannon.md)：只做白箱網頁／API、只報已實證漏洞，範圍窄很多
- [REA](./REA.md)、[Ghidra](./Ghidra.md)：Decepticon 的逆向工作負載用到的工具

## 資料來源

- https://github.com/BitterSecurity/Decepticon
- https://github.com/BitterSecurity/Decepticon/releases
- https://github.com/BitterSecurity/Decepticon/blob/main/TELEMETRY.md
- https://decepticon.red
- https://decepticon.red/install
- https://docs.decepticon.red/en/introduction/overview
- https://www.aiposthub.com/decepticon-pentestagent-hexstrike-ai-red-team-agent-compare-20261212/
