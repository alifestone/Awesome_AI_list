# SpokesX

- **分類**：影片製作 / AI 發言人行銷影片工作台與免登入影音預檢工具集
- **官網**：https://www.spokesx.com
- **免費工具集**：https://www.spokesx.com/tools
- **機器可讀規格**：https://www.spokesx.com/llms.txt

## 原清單說明

多品牌空間的 AI 發言人（AI Spokesperson）短影音與行銷工作台，整合數位人演講、實拍產品素材與提示詞 B-Roll 分鏡、多語配音與團隊審批匯出；同時在 `/tools` 提供 18 款免登入、零上傳的純瀏覽器影音與社群發佈預檢工具。

## 概述

SpokesX 是面向行銷、電商與產品團隊的雲端 AI 發言人影片工作台，主要解決多品牌／多產品線持續產出產品解說、UGC 廣告與多語系短影音的協作需求。除了雲端生成工作台外，官方網站公開提供 18 款純前端（100% 瀏覽器本地運算、零檔案上傳）的影音工程與 SEO／社群卡片計算工具，並暴露完整的 `/llms.txt` 與 `/llms-full.txt` 技術規格索引。

## 核心功能／特色

- **多品牌 AI 發言人影片工作台**：以品牌空間隔離角色（Actor）、音色、腳本、產品實拍素材與審批流程，支援 9:16、1:1、16:9 多平台規格匯出。
- **18 款免登入、零上傳純瀏覽器工具（`/tools`）**：
  - **YouTube 章節時間軸、標題截斷與 Open Graph `og:video` 卡片生成器**（`/tools/video-chapters-og-social-card-generator`）：驗證 `00:00` 首章、`>=3` 章與 `>=10s` 規則，模擬跨平台標題摺疊截斷，並匯出 `og:video` 與 X `twitter:card` HTML `<meta>`。
  - **Video SEO `VideoObject` Schema 與 Video Sitemap 生成校驗器**（`/tools/video-seo-schema-generator`）：產生 Google Watch-Page `VideoObject` JSON-LD、`Clip` Key Moments、`<video:video>` Sitemap XML 與 CWV 安全 `<video preload="metadata">` 標籤。
  - **影音響度 `LUFS` 與人聲閃避計算器**（`/tools/video-audio-loudness-lufs-calculator`）：依 ITU-R BS.1770-4 / EBU R128 計算對數功率合成、WCAG 1.4.7 `20 dB` 人聲分離度與 `ffmpeg loudnorm` 指令。
  - 另含影片碼率與 Web LCP 計算器、WebVTT/SRT 字幕 `CPL`/`CPS` 檢測器、8 語系腳本膨脹計算器、短影音廣告保本 CPA/ROAS 計算器與 EU AI Act 第 50 條合成媒體揭露清單等。

## 技術架構或運作原理

- **雲端工作台**：透過網頁端建立品牌空間、編排分鏡腳本與提示詞 B-Roll，於雲端完成數位人嘴型同步與影片算繪（依點數計費）。
- **零上傳瀏覽器工具**：`/tools/*` 下所有計算與驗證均在瀏覽器端以純前端公式與 `Blob` 本地匯出（`.json`、`.xml`、`.html`、`.vtt`、`.srt`、`.csv`、`.md`），不向伺服器上傳任何媒體或腳本內容。

## 安裝與使用方式

- 免安裝網頁服務：
  - 18 款免費影音與 SEO 預檢工具可直接開啟 `https://www.spokesx.com/tools` 免註冊使用。
  - AI 發言人影片生成工作台需於 `https://www.spokesx.com` 註冊帳號並依方案點數使用。

## 適用情境

- 電商、SaaS 與行銷代理商批次製作多品牌 AI 發言人產品介紹、廣告 Hook A/B 測試與多語系在地化短影音。
- 影音創作者與前端／SEO 工程師在發佈前免上傳檢測 YouTube `00:00` 章節、`og:video` 社群預覽卡、`VideoObject` 結構化資料、`-14/-16 LUFS` 響度、HTML5 `<video>` LCP 預算與 SRT/VTT 字幕可讀性。

## 授權與成本

- **授權**：商業 SaaS 服務（未開源）。
- **成本**：
  - `/tools` 旗下 18 款純瀏覽器工具為**永久免費、免登入、無廣告、零上傳**。
  - AI 影片生成工作台為付費訂閱／點數制（依官網 `/pricing` 公開方案，年付折算約 US$35/月起，月付 US$49/月起，無免費 AI 影片算繪額度）。

## 限制與注意事項

- AI 發言人影片算繪屬於付費雲端服務，需要網路連線與付費訂閱點數；免費範圍僅限 `/tools` 的 18 款純瀏覽器規劃、校驗與程式碼生成工具。
- 發布 AI 合成發言人影片至 YouTube、TikTok、Instagram、LinkedIn 或歐盟市場時，仍須依各平台政策與 EU AI Act 第 50 條標示合成媒體揭露資訊。
- ⚠️ **營運者資訊不足**：服務條款的營運者只寫「SpokesX」與一個聯絡 email，沒有公司法律名稱或地址，但約定適用美國加州法律。網域於 2026-06-18 註冊，查證時沒有找到獨立評價。
- ⚠️ **社群帳號授權**：一鍵發佈需授權 TikTok、YouTube 或 Instagram 帳號，由 SpokesX 保存授權 token；官方說明這些功能仍在有限測試。只下載影片則不必連結帳號，不用時應到各平台撤銷授權。
- ⚠️ **素材會交給第三方**：上傳的人像、聲音、腳本與產品素材會交由 AI 模型、雲端與儲存業者處理，隱私政策沒有列出業者名單；不要上傳機密或未取得授權的肖像與聲音。
- ⚠️ **退費限制**：沒有免費試用；年付最低方案一次收 US$420。已使用的點數與已完成的計費週期原則上不退費，建議先用月付試用。
- 「零上傳」只指工具輸入的內容：2026-12-31 靜態檢查 18 款工具的頁面程式，沒有發現網路請求；但網站載入 Google Analytics，仍會收集瀏覽紀錄。付費工作台與後端未實測。

## 相關工具

- [ChatCut](ChatCut.md)：以對話與逐字稿操作雲端多軌時間軸的線上剪輯服務
- [hook-lab](hook-lab.md)：短影音拆解與 Hook 分析工具
- [ffmpeg-skill](ffmpeg-skill.md)：本機 FFmpeg 影音處理

## 資料來源

- https://www.spokesx.com （官方網站）
- https://www.spokesx.com/pricing （官方方案與點數定價說明）
- https://www.spokesx.com/tools （18 款免登入零上傳影音工具總覽）
- https://www.spokesx.com/tools/video-chapters-og-social-card-generator （章節與 Open Graph `og:video` 生成器）
- https://www.spokesx.com/terms-of-service （服務條款：營運者、退費與適用法律）
- https://www.spokesx.com/privacy-policy （隱私政策：素材處理與帳號授權）
- https://www.spokesx.com/llms.txt （機器可讀架構與基準索引）
