# 🧩 模型

可以下載、自己跑的開放模型：本地推理模型、程式碼模型、資安模型、端側小模型、embedding、OCR、影像生成與圖層拆解模型。用途很明確的模型放在對應分類：動漫影片生成見 [🎬 影片製作](../03-影片製作/)，互動世界模型見 [🧊 3D 建模與生成](../02-3D-建模與生成/)。

## 本地可跑的通用 / 推理模型

### [Bonsai 2](Bonsai-2.md)

Prism ML 把 Qwen3.8-27B 的權重壓成三值 {−1, 0, +1}，27B 模型縮到約 6–7 GB，官方稱保留約 98% 表現。保留思考、工具呼叫與讀圖能力，262K context。Apache-2.0。

可以做到：
- 在一般筆電或單張消費級 GPU 上跑 27B 級的 agent 與推理。
- 長文件分析、整個 repo 的程式工作。
- 隱私敏感或離線環境；用 llama.cpp、MLX，甚至瀏覽器 WebGPU 執行。

### [Qwythos-9B](Qwythos-9B.md)

Empero 以 Qwen3.5-9B 全參數微調的推理模型，每個回答先輸出 `<think>` 推理，支援函式呼叫，context 可開到約 100 萬 tokens。提供 GGUF，可用 Ollama、LM Studio 跑。

可以做到：
- 在本機做 9B 級推理與工具呼叫實驗（Q4_K_M 約 5.6 GB）。
- 長 context 的實驗性用途。

### [Ornith 1.5](Ornith-1.5.md)

DeepReinforce 的開放權重家族：397B MoE 旗艦、35B-A3B MoE（每 token 啟用約 3B）與 9B 密集模型，另有手機用 9B-Mobile。256K context，MIT 授權，提供 GGUF，Ollama、llama.cpp 可跑。基準皆官方自報。

可以做到：
- 本機跑 9B（約 6.6 GB）或 35B-A3B（約 20 GB）的程式與 agent 任務。
- 手機端執行（9B-Mobile）。

### [Mellum2](Mellum2.md)

JetBrains 從零訓練的 MoE 模型，總參數 12B、每個 token 只啟用 2.5B，專為大型 AI 系統中高頻、延遲敏感的中間步驟設計。有 Instruct 與 Thinking 版本。Apache-2.0。

可以做到：
- 多模型系統中的路由與編排。
- RAG 前後處理、agent 子任務（規劃、驗證、準備 context），減少呼叫大模型的次數。
- IDE 內高吞吐的程式功能、私有部署。

### [Inkling 2 Mini](Inkling-2-Mini.md)

Thinking Machines Lab 的 26.4B MoE 多模態模型（啟用 3.4B），中間 12 層共用權重每個 token 跑三次（迴圈 Transformer），等效約 5.4B 啟用。官方檢查點約 20 GB（NVFP4＋MXFP8），32 GB 以上的 Mac 或 DGX Spark 可跑，1M context。官方自報 SWE-bench Verified 79.2%、DeepSWE 48.2%，coding 與 agent 表現接近或超過 Qwen3.8-27B。Apache-2.0。⚠️ 事實知識與中文較弱，用工具時可能未經確認就刪改檔案。

可以做到：
- 在 Mac 上離線跑 coding／終端機 agent，`ollama launch claude --model inkling-2-mini` 直接接 Claude Code。
- 讀螢幕截圖做電腦操作、讀文件與圖表。
- 記憶體不夠時改用 Unsloth GGUF（Q4 約 18 GB，1-bit 約 8 GB，品質遞減）。

### [Muse Glimmer 1.5](Muse-Glimmer-1.5.md)

Meta 的約 30B 稠密多模態模型，可讀文字、圖片與影片，1M context，專為本機 coding 與 agent 設計。官方 4-bit 版約 16–17.4 GB，適合 24 GB 顯卡或 32 GB Mac。模型卡列 AA Intelligence Index 34（v5.0.2）、DeepSWE 74.1，高於 Inkling 2 Mini 與 Qwen4-35B-A3B。Apache-2.0，另附使用政策。⚠️ 事實知識弱、常拒答；顯存不足時速度掉很多。

可以做到：
- 單張 24 GB 顯卡離線跑 coding／終端機 agent 與電腦操作，`ollama run muse-glimmer-1.5` 即可開始。
- 繁體中文輸出：CyberQ 實測 30 個樣本沒有混入簡體字。
- 16 GB 顯卡用 Unsloth Q4 版勉強可跑（32K context 約 26 tok/s，看圖很慢）。

## 程式碼模型

### [FrogNano-4B-2609](FrogNano-4B-2609.md)

Microsoft 從 Qwen3.5-4B 只用強化學習訓練的小型程式代理模型，搭配五工具的 Leaf 框架瀏覽程式碼、除錯、改檔、跑測試、產出 patch。官方自報 SWE-bench Verified 61.5%，定位為研究成果。

可以做到：
- 軟體工程與長程 coding agent 研究。
- 在沙箱中替有測試的 Python repo 產出候選 patch，再由人審查。

### [DaisyRose-27B](DaisyRose-27B.md)

RadixArk 的第一個模型：以 Qwen3.8-27B 為底、只用強化學習訓練約 1,200 個長程 agent 任務（每次最多 1.5 小時、上百次工具呼叫）。架構與模板不變，可直接替換 Qwen3.8-27B，保留讀圖與 256K context。官方自報 Terminal Bench 4.1 從 5.6 升到 12.0（基底分數實為 4.0 版），其餘程式與推理基準小幅進步。Apache-2.0，官方有 BF16／FP8／NVFP4，社群有 GGUF。

可以做到：
- 自架 coding agent／終端機 agent 的後端，處理長時間、多步驟的任務。
- 用 SGLang 單卡部署（FP8 約 29 GB）；24 GB 顯卡可改用社群 Q4_K_M GGUF（約 16 GiB）。
- 直接換掉現有流程裡的 Qwen3.8-27B。

## 資安模型

### [OrcaCyber Nano 1.0](OrcaCyber-Nano-1.0.md)

OrcaRouter 的 27B 視覺語言資安模型（Qwen3.5 系架構），可讀程式碼、日誌、反組譯與工具截圖，主打本機離線執行。只提供 GGUF（13 GB／15.7 GB），原生 llama.cpp 可跑，262K context。HF 需登入同意條件下載，授權標為 Qwen。⚠️ 公開的評測都是通用基準且為官方自報，資安專項成績尚未公布。

可以做到：
- 在 16 GB 顯卡上本機做逆向、漏洞分析、安全程式碼審查，樣本不必上雲。
- 日誌、告警、封包擷取的分流與事件回應。
- 讀反組譯器或掃描工具的截圖並解釋。

## 端側小模型

### [Needle](Needle.md)

Cactus Compute 給手機、穿戴裝置、機器人、車用、微控制器用的超小型模型，整個模型只有 8–29 MB。犧牲聊天能力，專攻工具呼叫、結構化抽取與 embedding。

可以做到：
- 在裝置上把離線語音／文字指令轉成函式呼叫。
- 從發票、通知、表單抽出型別化欄位或做分類。
- 依自己的工具集在本機微調，最小可縮到 2 層。

## Embedding

### [EmbeddingGemma 2](EmbeddingGemma-2.md)

Google DeepMind 的 740M 多模態 embedding 模型，把文字、程式碼、圖片、影片、音訊映射到同一個 768 維向量空間，可在手機、筆電上執行。支援 100 多種語言。Apache-2.0。

可以做到：
- 端側或筆電上的語意搜尋與 RAG（企業知識庫、程式碼搜尋、用語音搜音訊檔）。
- 分類、分群、去重、推薦、跨語言對齊。

## OCR／文件解析

### [Indra OCR](Indra-OCR.md)

Datalab 的輕量 OCR 模型組，只用 CPU（ONNX Runtime，不需 PyTorch 或 GPU），約 76 MB：把 PDF 和圖片轉成 Markdown、純文字或含座標框的 JSON，每行每塊都有版面標籤與閱讀順序。支援 80 多種語言，含簡繁中文、日文、韓文與直排。程式碼 Apache-2.0。⚠️ 權重為修改版 OpenRAIL-M：營收或募資超過 US$2,000 萬、或與 Datalab API 競爭的用途需付費授權。

可以做到：
- 在沒有 GPU 的機器上大量把 PDF、掃描檔轉成 Markdown 餵給 RAG（官方實測 32 核約 44 頁／秒）。
- 數位 PDF 直接讀文字層，只對圖片內文字做 OCR；加 `--math` 把公式轉成 LaTeX。
- 用本機網頁檢視器檢查每頁的行、區塊與閱讀順序，可和 Tesseract 並排比較。

## 影像生成

### [Qwen-Image-2.1](Qwen-Image-2.1.md)

阿里巴巴 Qwen 團隊的 7B 文生圖 + 圖像編輯模型，原生 2K 解析度，支援透明 RGBA。⚠️ 改用 Qwen Research License（非商用），和先前 Apache-2.0 的版本不同。

可以做到：
- 生成海報與含文字的圖像、透明貼圖與去背素材。
- 用最多 10 張參考圖做多物件合成，保留人物與產品的一致性。
- 用圈選、塗畫或 mask 做局部編輯。
- 商業用途需另取授權，或改用阿里雲託管 API。

### [FLUX 3 Image Klein](FLUX-3-Image-Klein.md)

Black Forest Labs 的 5.6B 文生圖 + 圖像編輯模型（另配 Qwen3-VL-4B 文字編碼器），最多 10 張參考圖，可在 prompt 裡用 bounding box 指定元素位置。蒸餾版 16 步。必須搭配 prompt upsampler。⚠️ FLUX Kommunity License：非商用，年營收低於 US$500 萬者可商用輸出。

可以做到：
- 用框選排版生成海報、插畫與含文字的圖像。
- 多參考圖合成，依框移動、替換或移除元素。
- 自架影像生成；微調或 LoRA 改用 Klein Base。

### [MiniMax-H3-Image](MiniMax-H3-Image.md)

MiniMax 從影音模型 MiniMax-H3 衍生的 33.1B 文生圖 + 圖像編輯模型（另配約 33B 的 Qwen3-VL 文字編碼器），各種長寬比直接輸出約 16 MP（4096×4096）大圖、不經放大，蒸餾到 6 步。最多 16 張參考圖。⚠️ 本機需資料中心級 GPU（約 135 GB 權重）；授權排除歐盟、英國、南韓、美國，年營收超過 US$100 萬或提供託管服務須另取授權。

可以做到：
- 一次請求直接生成 4K 級海報、概念美術與角色設定圖。
- 多參考圖合成（家具放進空房間、產品放進場景），3D 白模轉寫實圖。
- 用 SGLang 或 vLLM-Omni 自架 OpenAI 相容的生圖 API。

### [Ming-Image-0.2-Design-Layer](Ming-Image-0.2-Design-Layer.md)

螞蟻集團 inclusionAI 的圖層拆解模型（6B DiT）：把已完成的海報、電商圖拆成多張獨立可編輯的 RGBA 圖層。0.2 版新增角色拆件（依遮擋順序拆成頭髮、五官、四肢、衣物等，供 2D 動畫用）與用 bounding box 直接指定要抽出的物件。MIT。⚠️ 官方只驗證過單張 80 GiB GPU（權重約 65 GB）。

可以做到：
- 把扁平設計稿拆回圖層，再進設計軟體改字、換元素；搭配官方 skill 把圖片轉成可編輯簡報。
- 把角色立繪拆成部件，接 Live2D／Spine 類的 2D 骨骼動畫。
- 用框抽出重疊的前景物件，取得透明素材。

## 怎麼挑

- **筆電上跑最強的**：Bonsai 2；有 32 GB 記憶體、要跑 agent 或看圖：Inkling 2 Mini；**有 24 GB 顯卡**、要跑 coding agent 或寫繁體中文：Muse Glimmer 1.5；記憶體更少：Qwythos-9B。
- **自架 coding／終端機 agent 模型**：DaisyRose-27B；**程式碼研究**：FrogNano；**本機資安分析**：OrcaCyber Nano 1.0；**多模型系統裡的小幫手**（路由、RAG、子 agent）：Mellum2。
- **手機或嵌入式裝置**：Needle；**搜尋與 RAG**：EmbeddingGemma 2。
- **只用 CPU 把 PDF／掃描檔轉 Markdown**：Indra OCR（手寫、複雜表格、老舊掃描效果差；注意商用門檻）。
- **生圖**：Qwen-Image-2.1（注意非商用）、FLUX 3 Image Klein（需要框選排版時）、MiniMax-H3-Image（要直出 16 MP 大圖、有資料中心級 GPU 時）；**把現成的圖拆成可編輯圖層**：Ming-Image-0.2-Design-Layer（需 80 GB 級 GPU）；**動漫影片**：見影片製作類的 [Index-AniSora](../03-影片製作/Index-AniSora.md)；**可操控的互動世界／遊戲畫面**：見 3D 類「世界模型」的 [Matrix-Game](../02-3D-建模與生成/Matrix-Game.md)、[StreamRender-H3](../02-3D-建模與生成/StreamRender-H3.md)。
- **本地跑 Qwen 一直出問題**：先換推論引擎類的 [Qwen Fixed Chat Templates](../11-推論與訓練引擎/Qwen-Fixed-Chat-Templates.md)。
- 怎麼在本機跑這些模型，見 [推論與訓練引擎](../11-推論與訓練引擎/)。
