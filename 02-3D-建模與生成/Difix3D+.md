# Difix3D+

- **分類**：3D 建模與生成 / 3D 重建與高斯點雲（用單步擴散模型修復 NeRF／3DGS 的渲染瑕疵）
- **連結**：https://github.com/nv-tlabs/Difix3D （模型：https://huggingface.co/nvidia/difix 、https://huggingface.co/nvidia/difix_ref ；線上試用：https://huggingface.co/spaces/nvidia/difix ；專案頁：https://research.nvidia.com/labs/toronto-ai/difix3d/ ；論文：https://arxiv.org/abs/2503.01774 ）
- **後繼版本**：Fixer — https://github.com/nv-tlabs/Fixer （模型：https://huggingface.co/nvidia/Fixer ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：NVIDIA 多倫多 AI 實驗室等人發表，CVPR 2025 Oral、最佳論文入圍（repo 簡介）。截至 2026-12-23 約 1.4k 星，最近一次推送是 2025-06-28。⚠️ 官方在 2026-07-21 開 [issue #67](https://github.com/nv-tlabs/Difix3D/issues/67) 說明 Difix 是**上一代模型**，建議目前的工作改用 **Fixer**，本 repo 只做盡力維護。⚠️ 程式碼與權重限非商業（研究或評估）使用。

## 概述

NeRF 與 3D 高斯點雲（3DGS）在拍攝視角附近很漂亮，鏡頭一離開就容易出現漂浮物、破洞、模糊。Difix3D+ 用一個**單步擴散模型 Difix** 來修這些瑕疵：輸入一張有瑕疵的渲染圖（可再附一張乾淨的參考照片），輸出修好的圖。

它不是從照片直接生成 3D 的工具，而是加在既有 NeRF／3DGS 流程上的**修復與增強步驟**。

## 核心功能／特色

- **重建時修（Difix3D）**：訓練途中渲染新視角、用 Difix 修好，再當成額外訓練圖蒸餾回 3D，改善拍攝不足的區域。
- **渲染時修（Difix3D+）**：最後輸出畫面再過一次 Difix，補回殘留的模糊與瑕疵。
- **單步推論**：不必跑幾十步擴散，模型卡列 A100 0.355 秒、H100 0.223 秒一張。
- **NeRF 與 3DGS 共用同一個模型**：repo 附 nerfstudio（`ns-train difix3d`）與 gsplat 兩套範例。
- **參考圖引導**：`nvidia/difix_ref` 可吃一張參考視角，兩套重建範例用的都是它。
- **品質**：論文稱 FID 平均比基準方法好 2 倍，同時維持 3D 一致性（自評）。
- **附訓練程式碼**：可用自己的「瑕疵圖／乾淨圖」配對資料微調，支援單卡與多卡。

## 技術架構或運作原理

- 以 Stable Diffusion Turbo（`stabilityai/sd-turbo`）為基底的 UNet＋VAE，固定在 timestep 199 做一步去噪，提示詞固定用 `remove degradation`。
- 訓練資料來自 DL3DV-10K，損失為 L2＋LPIPS＋Gram。
- 模型卡列的輸入／輸出解析度為 576×1024。

## 安裝與使用方式

```bash
git clone https://github.com/nv-tlabs/Difix3D.git
cd Difix3D
pip install -r requirements.txt
```

修一張圖（`pipeline_difix` 在 `src/`，請在該資料夾執行或把它加進 `PYTHONPATH`；權重約 5.2 GB，自動下載）：

```python
from pipeline_difix import DifixPipeline
from diffusers.utils import load_image

pipe = DifixPipeline.from_pretrained("nvidia/difix_ref", trust_remote_code=True)
pipe.to("cuda")

image = pipe(
    "remove degradation",
    image=load_image("render.png"),
    ref_image=load_image("reference.png"),
    num_inference_steps=1, timesteps=[199], guidance_scale=0.0,
).images[0]
image.save("fixed.png")
```

沒有參考圖時改用 `nvidia/difix`，並拿掉 `ref_image`。

接在已訓練好的 3DGS 後面繼續優化（需先裝 gsplat，資料為 COLMAP 格式，影像檔名要分 `image_train_*`／`image_eval_*`）：

```bash
python examples/gsplat/simple_trainer_difix3d.py default \
    --data_dir ${DATA} --data_factor 4 --result_dir ${OUTPUT_DIR} \
    --no-normalize-world-space --test_every 1 --ckpt ${CKPT_PATH}
```

## 適用情境

- 手上的 3DGS／NeRF 場景在偏離拍攝路線時破圖，又無法補拍。
- 研究「用擴散先驗改善 3D 重建」，當基準或比較對象。
- 替重建場景輸出的飛越影片逐幀去瑕疵。

## 該用 Difix 還是 Fixer

| | Difix（本 repo） | Fixer（官方建議） |
| --- | --- | --- |
| 基底 | SD-Turbo（UNet） | Cosmos-Predict 0.6B（擴散 Transformer） |
| 發布 | 2025-06 | 2025-11 |
| 推論（官方，單張） | A100 0.355 秒、H100 0.223 秒 | A100 50.6 ms、H100 26.5 ms |
| 授權 | NVIDIA License，**限非商業** | 程式碼 Apache-2.0，權重 NVIDIA Open Model License，**可商用** |
| 環境 | pip 安裝 | 官方以 Docker（Cosmos 容器）執行 |
| 3D 重建整合範例 | 附 nerfstudio、gsplat 範例 | README 以圖片推論與訓練為主 |

要商用、要速度或開新專案：選 Fixer。要重現論文，或要現成的 nerfstudio／gsplat 漸進式更新範例：看本 repo。

## 授權與成本

- ⚠️ **NVIDIA License**：程式碼與模型只能用於研究或評估，衍生作品同樣受限，再散布需附完整授權。
- 模型另受 Stability AI 的 SD-Turbo 授權約束（`LICENSE.txt` 內附 Stability AI Community License）。
- 免費，本機執行，需 NVIDIA GPU。

## 限制與注意事項

- ⚠️ 官方已視為上一代，更新與支援都在 Fixer。
- ⚠️ 依賴版本舊且釘死（`diffusers==0.25.1`、`transformers==4.38.0`、`peft==0.9.0`），請用獨立環境。已有人因 diffusers 版本不同遇到匯入錯誤（issue #50）。
- ⚠️ 載入模型要開 `trust_remote_code=True`，會執行 Hugging Face 上的 Python 檔。2026-12-23 檢查 `nvidia/difix` 與 `nvidia/difix_ref` 的這些檔案，只有模型定義，未見網路或系統呼叫；要更保險可固定 `revision`。
- 修圖是生成式的，可能補出不存在的細節；官方也說不保證修好所有瑕疵。有使用者回報輸出出現異色色塊、反而拖累重建（issue #56），請先抽查修復結果。
- 參考圖與目標視角差太多時效果會變差（使用者回報，issue #47）。
- 模型卡沒有填顯存需求，只列 A100／H100、Linux 測試；消費級顯卡表現資料不足。
- 本次只做靜態檢查，未實際執行。

## 相關工具

- 同資料夾：3D Gaussian Splatting for model city（影片 → 3DGS 管線，可先重建再修）、SuperSplat（手動清漂浮點、發布）、SHARP（單張照片 → 3DGS 場景）。
- [nerfstudio](https://github.com/nerfstudio-project/nerfstudio)、[gsplat](https://github.com/nerfstudio-project/gsplat)（整合對象）

## 資料來源

- https://github.com/nv-tlabs/Difix3D （README、LICENSE.txt、原始碼、issues）
- https://huggingface.co/nvidia/difix 、https://huggingface.co/nvidia/difix_ref （模型卡）
- https://arxiv.org/abs/2503.01774 （論文摘要）
- https://github.com/nv-tlabs/Fixer 、https://huggingface.co/nvidia/Fixer （後繼版本）
