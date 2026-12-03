# video-autopilot-kit（已退休）

- **分類**：影片製作 / Agent 影片製作系統（從主題到成片）
- **連結**：https://github.com/Hao0321/video-autopilot-kit
- **後繼工具**：[Editkin](https://github.com/Hao0321/Editkin/releases/latest)

> **專案狀態（2026-12-03 查證）**：作者宣布 Video Autopilot（VA）已在 **2026-11-19 退休**，不再更新。2026-12-02 發布的 v0.29.0 是「退休版」，移除了所有程式（Python、MCP 伺服器、工作流程合約、知識庫、範本），只留說明文件、CHANGELOG，以及一個「退休公告」版的 `video-autopilot` skill。GitHub 描述改為「Retired — use Editkin」。作者建議改用 Editkin 剪片，並刪掉電腦裡的 `video-autopilot` skill，免得 AI 繼續呼叫它。repo 沒有封存，舊版（v0.28.1 和更早）的標籤與 Release 仍可下載，但不再維護、不修問題，也不建議再用。

## 原清單說明

YouTube／短影音自動化框架（繁中文件）：長片、Shorts、訪談三條產線，ffmpeg QA，問卷式填入自己頻道的設定。

> **查證結果**：這段描述的是退休前的版本（查證時為 v0.23.0）。現行的 v0.29.0 已經沒有任何可執行的程式，以上功能都不存在了。

## 概述

video-autopilot-kit 原本是 Hao0321 Studio 從自己的實戰創作系統中抽出來的開源框架，用於 YouTube 與短影音自動化，提供方法論與知識庫、用程式擋下不合格剪法的「機械閘門」，以及素材處理與 QA 工具。後期（v0.23 起）它改成 Editkin 的「agent 端剪輯規則」：AI agent 讀 Kit、檢查素材，再透過 Editkin 的本機 MCP 工具準備、審核、套用與輸出可編輯的 `edit-plan/v4` 剪輯計畫。

現在這部分已整合進 Editkin 本身，Kit 只剩退休公告。查詢當下（2026-12-03）約 2.4k 顆星。

## 改用 Editkin

Editkin 是 Hao0321 的本機影片剪輯器，有可修改的時間軸、共用的 EditGraph，以及讓 AI 工具操作剪輯的結構化 MCP 指令。

- **取得方式**：到 [Releases](https://github.com/Hao0321/Editkin/releases/latest) 下載安裝檔（Windows x64、macOS 12.5 以上 universal）。查證時最新版是 0.33.0（2026-12-02）。安裝檔**沒有數位簽章，也沒有 Apple 公證**，Windows SmartScreen 與 macOS Gatekeeper 會攔下，要手動放行。
- **授權**：0.16.0 起是**免費、可永久商用的閉源軟體**。GitHub 上的原始碼停在 0.15.0-preview.20261029（GPL-3.0-or-later），之後不再更新，留給想自己 fork 的人。
- **讓 AI 剪片**：打開 Editkin，按「讓 AI 幫我剪片」（舊版叫「連接 AI 助手」），選 Claude Code、Codex 等 AI，照畫面設定，再重開 AI 或開新對話，直接跟 AI 說想剪什麼。網頁版的聊天 AI 不能用。
- **功能（依 0.33.0 release notes）**：自動字幕（本機語音辨識）、字幕位置與部分上色、片段變速、調色節點與 LUT、框選霧化遮臉或車牌並追蹤、長片切短片、批次自動剪輯、Shorts。
- **網頁版**：原始碼可以 build 出瀏覽器版介面，能匯入、預覽與編輯時間軸，但不能輸出影片，也不會自動存檔；語音辨識等自動流程要用桌面版。

## 舊使用者怎麼處理

- **舊專案**：v0.25.0 以後經由 Editkin 剪的片，專案存在 Editkin 裡，用「開啟專案」就能繼續改。v0.25.0 以前用 Python 直接輸出的片沒有可再編輯的專案檔，要把素材放進 Editkin 重剪。素材和成片都留在原資料夾，移除 VA 不會動到。
- **移除（用 `install_or_upgrade.py` 安裝的人）**：在 Kit 資料夾跑一次更新，程式會被移除並備份到 `.video-autopilot/backups`，Codex 的 skill 換成退休公告；`videos/`、`profiles/`、`config.py` 不會動。

  ```bash
  python install_or_upgrade.py --install-root . --apply --install-skill
  ```

  設了排程自動更新（`release_manager.py auto`）的人，下次自動更新時也會換成退休版，但不會動 skill 資料夾，要自己刪。
- **手動移除**：刪掉 `video-autopilot` skill 資料夾，再重開 AI。Claude Code 在 `~/.claude/skills/video-autopilot/`（或專案的 `.claude/skills/video-autopilot/`），Codex 在 `~/.codex/skills/video-autopilot/`（有設 `CODEX_HOME` 則在其下）。
- 設過環境變數 `EDITKIN_VIDEO_AUTOPILOT_SKILL`，或在 `editkin` 的 MCP 設定加過 `EDITKIN_MCP_PROFILE=va` 的人，要把它們刪掉，再到 Editkin 重新連一次 AI。

## 退休前的功能（僅供參考）

退休前的版本（約 v0.23–v0.28）提供：

- 教學長片、直式 Shorts、線上訪談三條產線，各自有「知識層 → 機械閘門 → 一鍵驅動」。
- 38 組調色、動態、轉場濾鏡的統一濾鏡庫。
- Editor 中立的 QA（頻閃、無聲空檔、字幕同步、音畫同步、BGM 覆蓋率等）。
- 競品短片拆解（剪輯速度、剪點間距、LUFS）、頻道成效追蹤、健康檢查。
- 「沒有出處就不給數字」的繁中創作方法論知識庫。

這些在 v0.29.0 都已移除，只能從舊 Release 取得，而且不再維護。

## 適用情境

- **曾經裝過 VA 的人**：照上面步驟移除 skill，改用 Editkin。
- **想找讓 AI agent 操作時間軸剪片的工具**：直接看 Editkin，不要再裝這個 Kit。
- **想研究短影音品管閘門的設計**：可以翻舊版 Release 的原始碼與知識庫，但不要拿來正式使用。

## 授權與成本

- **Kit**：MIT，免費。
- **Editkin**：0.16.0 起免費、可商用，但閉源；0.15.0-preview 以前的原始碼是 GPL-3.0-or-later。

## 限制與注意事項

- Kit 已退休，現行版本沒有任何可執行的程式；舊版不修問題。
- Editkin 安裝檔未簽章、未公證，安裝時要手動略過系統警告；請只從官方 Releases 下載。
- Editkin 現行版本是閉源，GitHub 原始碼凍結在 0.15.0-preview，與實際發布的版本差距會越來越大。
- Editkin 的部分功能仍在實機驗證中，例如 release notes 寫明 Intel／AMD 顯示卡的硬體解碼尚待實機測試。

## 相關工具

- [ffmpeg-skill](ffmpeg-skill.md)：本地 FFmpeg 剪輯 agent skill
- [MoneyPrinterTurbo](MoneyPrinterTurbo.md)、[OpenMontage](OpenMontage.md)：從主題到成片的自動化系統

## 資料來源

- https://github.com/Hao0321/video-autopilot-kit （README 退休公告、commit 紀錄，以 GitHub API 取得）
- https://api.github.com/repos/Hao0321/video-autopilot-kit （repo 中繼資料：描述、星數、MIT 授權、未封存）
- https://github.com/Hao0321/Editkin （README、README.zh-TW：授權變更公告、MCP 整合、網頁版限制）
- https://github.com/Hao0321/Editkin/releases （0.33.0 release notes：平台、簽章狀態、功能）
