# Zword

- **分類**：資安 / 逆向工程
- **連結**：https://github.com/sai2fast/zword

## 概述

Zword 是以 Rust 寫成、專為 AI agent 設計的逆向工程引擎：讀取執行檔、函式庫、韌體與 app 套件，找出所有函式、追蹤參照，並把機器碼反編譯成有型別的 C 虛擬碼。和 [REA](./REA.md) 這類「呼叫既有反編譯器的協調層」不同，Zword 自己就是反編譯器，不需要 Ghidra、IDA 或 JVM。

發佈成兩個執行檔：給終端與腳本用的 `zword`，以及可讓多個 agent 共用的 MCP server `zword-mcp`。每個回答都會標明哪些是直接從檔案讀到、哪些是推論出來的，函式帶有 `complete`／`partial` 狀態，虛擬碼會引用原始指令位址。

查閱時（2026-12-11）最新版為 v0.2.1（2026-12-10），GitHub 約 2.1k stars。專案 2026-12-07 才建立，非常新。

## 核心功能／特色

- **整個二進位一次反編譯**：README 稱 12,000 個函式的 Python 3.12（stripped）約 6.7 秒反編譯完，五個實際二進位共 34,063 個函式 18 秒完成、0 失敗。
- **MCP 原生**：一次呼叫就能 find、decompile、callers、caller_args、find_string、diff_binaries 等；回答預設精簡、分頁回傳（附 `next_call`），大函式也塞得進 context。可用 HTTP 讓多個 agent 共用一個 server，中斷的全量掃描可接續。預設只暴露核心工具，專門工具讓 agent 按需探索（`--tools all` 可全開）。
- **其他工具**：C++ 類別與 vtable、Objective-C／Swift metadata、位元組／指令／常數搜尋、模擬執行單一函式（例如跑解碼函式）、載入 PDB／DWARF 與自訂 struct、函式庫簽章辨識 stripped 靜態連結程式、重新命名並保存、對執行中程式下中斷點除錯。
- **支援格式**：
  - ELF、PE/PE32+（.exe/.dll/.sys/.efi）、Mach-O（thin、universal、fileset）
  - 指令集：x86-64、i386、AArch64（含 arm64e）、ARM32/Thumb、RISC-V、PowerPC、MIPS、SPARC、AVR、Xtensa、PS2 R5900、Cell PPU/SPU
  - Apple：IPSW、kernelcache、dyld shared cache、IMG4、iBoot、SEP、APFS、OTA 等
  - .NET CIL、Android DEX、Java class/JAR、WebAssembly
  - 容器：ZIP、IPA、APK、UDIF 映像檔、靜態函式庫；PS1–PS5、初代 Xbox 的執行檔與光碟／套件格式
- **與 Ghidra／IDA 互通**：`zword interop-import` 讀 Ghidra XML、IDA `.idc`／`.map`、`nm` 輸出或 CSV 的名稱與註解；`interop-export` 寫回 IDAPython 或 Ghidra 腳本。

## 作者自報的基準測試

以下數字都來自專案 README，是作者自己跑的：

- **DecBench**（Noelo Lab 的開放反編譯器基準）：v0.2.1 在三個測試集都拿下不用 LLM 的反編譯器中最高分，未最佳化程式碼 58.0%（IDA Pro 49.1%、Ghidra 37.5%）。但這是作者用 DecBench 的評分器自行跑分，**還不是官方排行榜成績**；型別還原一項仍是其他工具領先。
- **速度**：八個二進位全函式反編譯，Zword 0.2.1 共 78 秒，Ghidra 12.2 約 39 分鐘、Kuna 約 62 分鐘；峰值記憶體加總 338 MiB 對 13,158 MiB（Ghidra）。
- **正確性**：反編譯結果重新編譯後與原機器碼比對，1,600 個函式中 Zword 1,203 個全部輸入一致，Ghidra 988、Kuna 779。
- **可讀性**：105 個函式逐一和 Ghidra 12.2 比較，53 勝 33 負 18 平，`goto` 少約 35%，沒有 `DAT_` 佔位名稱。

## 安裝與使用方式

下載 Linux／Windows／macOS（x86-64 與 ARM64）預建套件，解壓後加入 `PATH`；或用 Rust 1.98 以上從原始碼建置。

```bash
# 從原始碼建置
cargo install --locked --path . --bin zword --bin zword-mcp

# 自動登錄到 Claude Code、Claude Desktop、Cursor、Pi（不覆寫既有設定、會先備份、不連網；--print 只預覽）
zword-mcp setup

# 手動登錄到 Claude Code
claude mcp add zword -- /abs/path/zword-mcp --store /abs/path/zword-store --import-root /abs/path/samples

# 多個 agent 共用一個 server（HTTP，僅綁 loopback）
zword-mcp --listen 127.0.0.1:8765 --store /abs/path/zword-store --import-root /abs/path/samples
claude mcp add --transport http zword http://127.0.0.1:8765/mcp

# 終端機用法
zword find-function ./app parse_header
zword callers ./app parse_header
zword decompile ./app parse_header --text
zword sweep-export ./app --output app.tsv   # 全部反編譯
```

設定完成後即可問 agent：「app.exe 裡呼叫 `CreateFileW` 的函式在做什麼？」

## 適用情境

- 惡意程式分析、事件回應時快速初步分類：一開始就把整個樣本反編譯完
- 每個版本都做修補比對（patch diffing）與回歸追查
- 韌體、Apple 平台（IPSW、kernelcache）、遊戲主機執行檔的研究
- 在 CI 或雲端大量掃描樣本（單一二進位約 60 MB 記憶體）
- CTF 逆向題、讓 agent 協助理解沒有原始碼的程式

## 授權與成本

- **授權**：Apache-2.0；第三方元件保留各自授權，發佈檔附 `THIRD-PARTY-NOTICES.txt`。
- **成本**：免費。agent 所用的 LLM 費用另計。

## 限制與注意事項

- **非常新**：2026-12-07 建立，版本仍在 0.x，介面與輸出可能還會變動。
- **基準測試皆為作者自報**：DecBench 成績尚非官方排行榜，型別還原不是最強；速度數據來自 32 核心機器的 release-candidate 版本（比較測試則釘在單核）。
- 反編譯結果仍可能不完整或有誤（函式會標 `partial`），重要結論須對照原始指令自行驗證。
- 只能用在你擁有或取得授權分析的軟體上；分析內容會隨 agent 送到 LLM 供應商。
- 除錯功能（`debug_run` 等）會實際執行目標程式，不受信任的樣本應在隔離環境處理。

## 相關工具

- [REA](./REA.md)：多目標逆向的 MCP 協調層，原生分析需要 Hopper／Ghidra／IDA
- [Ghidra](./Ghidra.md)、[GhidraMCP](./GhidraMCP.md)：Zword 的主要比較對象；可透過 interop 匯入／匯出名稱與註解
- IDA Pro、Binary Ninja、angr、Kuna、radare2／rizin（README 中的比較對象）

## 資料來源

- https://github.com/sai2fast/zword
- https://github.com/sai2fast/zword/releases/tag/v0.2.1
- https://decbench.com
