# SHARP

- **分類**：3D 建模與生成 / 3D 重建與高斯點雲（單張照片 → 3D 高斯點雲場景，做新視角合成）
- **連結**：https://github.com/apple/ml-sharp （模型：https://huggingface.co/apple/Sharp ；專案頁：https://apple-aiml-research.github.io/ml-sharp/ ；論文：https://arxiv.org/abs/2512.10685 ）

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Apple 機器學習研究團隊發表，論文〈Sharp Monocular View Synthesis in Less Than a Second〉（ICLR 2026，arXiv 2512.10685，v1 2025-12-11、v2 2026-02-27）。GitHub repo 2025-12-12 建立，截至 2026-12-02 約 9.4k 星、688 fork，最近一次推送 2026-09-11，主分支只有少量 commit，未確認有正式 release。GitHub API 回傳的完整名稱是 `apple-aiml-research/ml-sharp`，`apple/ml-sharp` 也能開啟。Hugging Face 模型頁上月下載約 19.6k，有 28 個 Space 使用它。⚠️ 程式碼與模型權重的授權不同，權重僅限非商業研究，見「授權與成本」。

## 概述

SHARP 只吃一張照片，用神經網路前饋一次（不做逐場景最佳化），在一般 GPU 上不到一秒就推論出整個場景的 3D 高斯點雲（3DGS）。輸出是標準 3DGS `.ply`，可以在附近的視角重新渲染（官方稱一般 GPU 上超過 100 FPS），讓一張靜態照片變成可以小幅移動鏡頭的 3D 場景。

它做的是**場景級的新視角合成**，不是單一物件生成：重點是照片原視角附近的寫實效果，並不會補出物體背面或遠離原機位的完整幾何。這點和同資料夾的 Idol（單圖生成可旋轉的 3DGS 物件）不同。

## 核心功能／特色

- **單張照片、不到一秒**：一次前饋推論就輸出 3D 高斯，官方稱比先前最佳方法快三個數量級。
- **公制尺度**：論文強調輸出的表示有絕對尺度（metric），鏡頭移動可以用實際距離指定。
- **品質**：官方稱在多個資料集上達到新的 SOTA，LPIPS 比先前最佳模型降低 25–34%、DISTS 降低 21–43%（自評）。專案頁有與 Gen3C、ViewCrafter、TMPI、Flash3D、LVSM、SVC 在 Unsplash、ETH3D、Middlebury、ScanNet++、Tanks and Temples、Booster、WildRGBD 上的比較影片，但頁面沒有逐資料集的數字表。
- **標準輸出**：3DGS `.ply`，可用一般公開的 3DGS 檢視器／渲染器開啟（例如 SuperSplat）。座標採 OpenCV 慣例（x 向右、y 向下、z 向前），場景中心大約在 (0, 0, +z)。
- **跨平台推論**：預測高斯可在 CPU、CUDA、Apple Silicon（MPS）上跑；渲染軌跡影片目前只支援 CUDA。

## 技術架構或運作原理

- 輸入單張影像，神經網路一次前饋直接迴歸出 3D 高斯的參數（位置、尺度、旋轉、顏色、不透明度），不需要像傳統 3DGS 那樣用多張照片逐場景訓練。
- 渲染用 gsplat（CUDA）光柵化高斯，產生新視角或相機軌跡影片。
- 模型參數量、訓練資料細節，本次未從官方頁面確認，資料不足（請見論文）。

## 安裝與使用方式

```bash
git clone https://github.com/apple/ml-sharp
cd ml-sharp
conda create -n sharp python=3.13
conda activate sharp
pip install -r requirements.txt
sharp --help   # 確認安裝成功
```

從一個資料夾的照片預測 3DGS（第一次執行會自動下載權重到 `~/.cache/torch/hub/checkpoints/`）：

```bash
sharp predict -i /path/to/input/images -o /path/to/output/gaussians
```

手動下載權重再指定：

```bash
# 從 Apple CDN
wget https://ml-site.cdn-apple.com/models/sharp/sharp_2572gikvuh.pt
# 或從 Hugging Face
hf download apple/Sharp sharp_2572gikvuh.pt --local-dir .

sharp predict -i /path/to/input/images -o /path/to/output/gaussians -c sharp_2572gikvuh.pt
```

渲染相機軌跡影片（需 CUDA GPU；gsplat 第一次啟動要花一段時間初始化）：

```bash
sharp predict -i /path/to/input/images -o /path/to/output/gaussians --render
# 或對已輸出的 .ply 另外渲染
sharp render -i /path/to/output/gaussians -o /path/to/output/renderings
```

沒有 NVIDIA GPU 時，可以在 Mac／CPU 上只做 `predict`，再把 `.ply` 丟進 SuperSplat 等網頁檢視器看。

## 適用情境

- 把一張照片變成可以小幅推拉、平移鏡頭的 3D 場景（「3D 照片」、視差動畫）。
- 為影片或 MV 從單張關鍵幀做出帶景深的鏡頭運動，再用 3DGS 渲染。
- 研究單目新視角合成、前饋式 3DGS 的基準與比較對象。
- 快速取得帶公制尺度的場景 3DGS，給後續 3D 工具參考。

## 授權與成本

- **程式碼**（`LICENSE`）：Apple 的寬鬆授權（類 BSD），可使用、修改、再散布原始碼與二進位，需保留版權聲明，不可用 Apple 名稱背書；未限制商用。部分子元件另有授權，列在 `ACKNOWLEDGEMENTS`。
- ⚠️ **模型權重**（`LICENSE_MODEL`，Apple Machine Learning Research Model License Agreement，Hugging Face 標為 `apple-amlr`）：**僅限研究用途**，定義為「非商業的科學研究與學術開發」，明確排除任何商業利用、產品開發或用於商業產品與服務。微調、重訓等衍生模型也只能用於研究；再散布需附上授權並加註指定的歸屬文字。Apple 可因違約終止授權。
- **成本**：開源免費，本機執行。Hugging Face 上沒有推論服務供應商部署。

## 限制與注意事項

- ⚠️ 權重不可商用，做商業專案或產品不能直接用官方 checkpoint。
- 新視角品質集中在原機位附近；鏡頭移動太大時，被遮擋或照片外的區域沒有資訊，會出現破洞或模糊。
- 不是物件生成模型，不會補出完整的背面，也不輸出網格；需要可旋轉的單一物件或網格，請改用 Idol、TRELLIS.2 等。
- 影片渲染（`--render`、`sharp render`）目前只支援 CUDA GPU。
- repo 更新不頻繁，未確認有正式版本標籤；GitHub API 顯示 issues 功能關閉。
- 品質數字與比較為官方自評。

## 相關工具

- 同資料夾：Idol（單圖生成 3DGS **物件**）、SuperSplat（檢視、清理、發布 `.ply`）、3D Gaussian Splatting for model city（多張照片／影片重建 3DGS）、World Labs、HY-World 2.0（生成可走動的整個世界）。
- [gsplat](https://github.com/nerfstudio-project/gsplat)（渲染後端）

## 資料來源

- https://huggingface.co/apple/Sharp （模型卡）
- https://apple-aiml-research.github.io/ml-sharp/ （專案頁）
- https://github.com/apple/ml-sharp （README）
- https://api.github.com/repos/apple/ml-sharp （repo 中繼資料）
- https://raw.githubusercontent.com/apple/ml-sharp/main/LICENSE （程式碼授權）
- https://raw.githubusercontent.com/apple/ml-sharp/main/LICENSE_MODEL （模型權重授權）
- https://arxiv.org/abs/2512.10685 （論文摘要）
