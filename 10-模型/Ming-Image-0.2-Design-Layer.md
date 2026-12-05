# Ming-Image-0.2-Design-Layer

- **分類**：模型 / 影像生成（圖層拆解）
- **連結**：https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer
- **相關文章**：https://www.aiposthub.com/ming-image-02-design-open-model-vram-workflow/

## 原清單說明

（原清單僅提供連結，無說明。）

## 概述

Ming-Image-0.2-Design-Layer 是螞蟻集團 inclusionAI 的「可編輯圖層拆解」模型（HF repo 建立於 2026-11-25）：輸入一張已經完成的設計圖（海報、電商圖、版面），輸出多張各自獨立、可編輯的 RGBA 圖層 PNG。它不是一般的文生圖模型，而是把扁平的圖拆回圖層，方便後續在設計軟體裡修改，或轉成可編輯的簡報。

0.2 版在 0.1 版的一般設計拆解之外，新增兩種模式：

- **角色拆件（character rigging）**：把角色插畫依「前到後」的遮擋順序拆成頭飾、頭髮、眼鏡、五官、四肢、衣物、背景等部件，可接 2D 角色動畫。
- **Bounding box 指定拆解**：直接用 0–999 正規化的 `xyxy` 框指定要抽出的前景物件（1000×1000 座標系），不需要先改寫 prompt，重疊的物件也能分開。

推論程式碼與取樣設定和 0.1 版相同。同系列另有 Ming-Image-0.2-Design（6B，設計圖生成），和本模型分開下載。

## 模型規格

| 項目 | 內容 |
| --- | --- |
| DiT | 6B（官方） |
| 組成 | 多模態理解模型（`mllm/`，BailingMM2 MoE lite 架構，約 34 GB）＋ connector（約 6.2 GB）＋ DiT（`transformer/`，約 24.6 GB）＋ VAE |
| 權重總大小 | 約 65 GB（依 HF 檔案清單加總） |
| 工作解析度 | 512 或 1024 兩檔，輸出保留輸入圖長寬比 |
| 建議設定 | 12 步、CFG 2.0、BF16 |
| 官方驗證硬體 | 單張 80 GiB 顯存的 CUDA GPU |

## 核心功能／特色

- 一般設計拆解：輸入圖片＋詳細的圖層描述（`--prompt`），或省略 prompt、用 `--num-layers N` 指定層數。prompt 中宣告的層數決定輸出張數。
- 角色拆件需要先用官方的 character-rigging prompt rewriter 產生部件規劃，再送進模型。
- 一般拆解與角色拆件可用 `Ling-3.2-flash` 或 `qwen3.8-27B` 做 prompt 增強（PE）；bbox 模式不需要。
- 官方提供兩個 agent skill（在 ling-cookbook）：[ling-ui-design](https://github.com/inclusionAI/ling-cookbook/tree/main/resources/recommended-skills/ling-ui-design)、[image-to-editable-ppt](https://github.com/inclusionAI/ling-cookbook/tree/main/resources/recommended-skills/image-to-editable-ppt)（圖片轉可編輯簡報）。

## 訓練方式

模型卡未說明訓練資料與流程 → **資料不足**（官方中文部落格在微信公眾號，本條目未讀取）。

## 評測表現

模型卡只有範例圖，沒有量化 benchmark → **資料不足**。

## 本地執行／使用方式

推論程式碼：https://github.com/inclusionAI/Ming-Image （MIT）

```bash
git clone https://github.com/inclusionAI/Ming-Image
cd Ming-Image
pip install -r requirements.txt

# 一般設計拆解
python infer.py \
  --model inclusionAI/Ming-Image-0.2-Design-Layer \
  --task layer-decompose \
  --input-image assets/layer_samples/christmas_poster_input.png \
  --prompt assets/layer_samples/christmas_poster_prompt.txt \
  --attn-implementation flash_attention_2 \
  --resolution 512 \
  --output-dir outputs/layers

# bbox 指定拆解：改用 bbox_input.png / bbox_prompt.txt（框座標寫在 prompt 檔內）
# 角色拆件：改用 rigging_input.png / rigging_prompt.txt（先跑 prompt rewriter）
```

部署建議用 [vLLM-Omni](https://github.com/vllm-project/vllm-omni/blob/main/recipes/inclusionAI/Ming-Image.md)。權重也放在 [ModelScope](https://www.modelscope.cn/models/inclusionAI/Ming-Image-0.2-Design-Layer)。

模型卡與相關文章都沒有提到 ComfyUI 支援。

## 適用情境

- 把扁平的海報、電商圖、AI 生成的設計稿拆回圖層，再進 Photoshop／Figma 修改文字或換元素。
- 圖片轉可編輯簡報（搭配 image-to-editable-ppt skill）。
- 把角色立繪拆成部件，給 Live2D、Spine 之類的 2D 骨骼動畫使用。
- 用框指定要抽出的物件，取得乾淨的透明去背素材。

## 授權與成本

- 模型權重與推論程式碼皆為 **MIT**，可商用。
- 自架需大顯存 GPU，無官方託管 API 資訊。

## 限制與注意事項

- ⚠️ 官方只驗證過**單張 80 GiB 顯存**的 GPU，權重合計約 65 GB；相關文章也沒有找到經驗證的 24 GB 消費級顯卡設定。
- 工作解析度只有 512／1024 兩檔，大圖細節可能不足。
- 一般拆解和角色拆件的品質依賴詳細的圖層描述，最好先跑 prompt 增強（又需要一個 LLM）。
- 模型卡沒有量化評測，效果只能從範例圖判斷。
- 相關文章（2026-11-27）寫道 0.2 Design-Layer「尚未開放下載」，但 HF 上已經公開，該文這部分已過時；文中 CFG 1.0、2048×2048 的設定是另一個模型 Ming-Image-0.2-Design 的，不適用本模型。

## 相關模型

- Ming-Image-0.2-Design（設計圖生成）：https://huggingface.co/inclusionAI/Ming-Image-0.2-Design
- Ming-Image-0.1-Design-Layer（前一版，有線上 [demo](https://huggingface.co/spaces/Xiaolong-Wang/Ming-Image-0.1-Design-Layer)）：https://huggingface.co/inclusionAI/Ming-Image-0.1-Design-Layer
- 同類型的透明圖生成可參考 [Qwen-Image-2.1](Qwen-Image-2.1.md)（生成 RGBA，而非拆解既有圖）。

## 資料來源

- https://huggingface.co/inclusionAI/Ming-Image-0.2-Design-Layer （模型卡）
- https://huggingface.co/api/models/inclusionAI/Ming-Image-0.2-Design-Layer （建立日期、檔案清單與大小、mllm/config.json）
- https://github.com/inclusionAI/Ming-Image （授權）
- https://www.aiposthub.com/ming-image-02-design-open-model-vram-workflow/ （2026-11-27，顯存與發布背景）
