# MIT 6.5940 EfficientML

- **分類**：學習資源 / 課程 / 教材
- **課程網站**：https://hanlab.mit.edu/courses/2026-fall-65940（https://efficientml.ai 會轉到 https://hanlab.mit.edu/course）
- **搭配程式碼**：https://github.com/mit-han-lab/llm-awq（同實驗室的 AWQ／TinyChat 官方實作）

## 原清單說明

（使用者新增，無原清單說明。使用者附上的介紹文：https://www.aiposthub.com/mit-65940-tinyml-efficient-ai-free-course-guide-20261201/）

> **查證結果**：MIT 6.5940「TinyML and Efficient AI Computing」，由 MIT Han Lab 的 Song Han（副教授）與 Shang Yang 授課，查詢當下（2026-12-02）最新一期是 2026 秋季，課程快結束（12/10 期末報告、12/13 交報告）。往期：2024 秋、2023 秋（當時名稱 *TinyML and Efficient Deep Learning Computing*），2022 秋課號為 6.S965。投影片與錄影公開，但頁尾只寫 *Copyright © MIT Han Lab*，沒有標示開放授權。
>
> llm-awq 是 Han Lab 的 AWQ 論文（MLSys 2024 最佳論文）官方程式碼，MIT 授權，約 3.7 千星，最後一次推送 2025-07-17。課程網站沒有直接點名 llm-awq；它對應的是課程裡 LLM 量化與部署的內容（第 13 講、Lab 5「在筆電上部署 LLM」），可以當作延伸閱讀的實作。
>
> 介紹文（aiposthub）大方向正確，但有幾處與官方頁面不符：它引用的影片是 2023 秋版；說有「AI agents」「多模態系統」單元、C/C++ TinyChatEngine kernel lab、Once-for-All，2026 秋的官方課表都沒有；說 lab 都放在 GitHub，實際是 Colab、Dropbox 壓縮檔與 Google Drive；說「材料免費開放」，官方沒有授權聲明。以下內容以官方課程頁為準。

## 概述

這門課教的是「讓深度學習模型變小、變快、能跑在資源有限的裝置上」：剪枝、量化、神經架構搜尋、知識蒸餾，再延伸到微控制器上的 TinyML，以及 LLM、ViT、擴散模型的壓縮與部署，最後談分散式訓練。官方定位是博士班程度。

講者 Song Han 的實驗室本身就是這些方法的來源之一（AWQ、SmoothQuant、MCUNet、TinyEngine 等），所以課程內容和實驗室的研究程式碼可以互相對照。

## 核心功能／特色

- **錄影與投影片公開**：每講附 YouTube 影片與 PDF 投影片（Dropbox），部分講次（章節標題頁、客座講座、期末報告）沒有連結；直播入口 https://live.efficientml.ai/，頻道 https://www.youtube.com/c/MITHANLab。
- **作業可自己做**：Lab 0、2、3、4 是 Colab notebook，Lab 1 是 Dropbox 壓縮檔，Lab 5 放在 Google Drive；非 MIT 學生無法交作業（Canvas），但可以自己跑。
- **涵蓋生成式 AI**：第二章專講 LLM 量化與部署、後訓練、長 context、ViT、擴散模型。
- **搭配 llm-awq**：想看 4-bit 權重量化實際怎麼寫，可直接讀 AWQ 搜尋、W4A16 CUDA kernel 與 TinyChat 推論的原始碼。

## 課程／教材結構

**2026 秋季課表（依課程頁）**

- **基礎**：L1 Introduction、L2 Basics of Deep Learning
- **Chapter I：Efficient Inference**
  - L3–4 Pruning and Sparsity（Part I、II）
  - L5–6 Quantization（Part I、II）
  - L7–8 Neural Architecture Search（Part I、II）
  - L9 Knowledge Distillation
  - L10 MCUNet：TinyML on Microcontrollers
  - L11 TinyEngine and Parallel Processing
- **Chapter II：Model Optimization for Generative AI**
  - L12 Transformer and LLM
  - L13 LLM Quantization and Deployment
  - L14 LLM Post Training
  - L15 Long Context LLM
  - L16 Vision Transformer
  - L17–18 Diffusion Model（Part I、II）
  - L19、L22 Distributed Training（Part I、II）
  - L20–21 客座講座（含 Efficient Inference in Production）
- **L23–25**：期末專題報告

**實驗課**：Lab 0（Colab 暖身）、Lab 1 GPU Basics、Lab 2 Pruning、Lab 3 Neural Architecture Search、Lab 4 Quantization、Lab 5 LLM deployment on laptop。另有期末專題點子文件。

**修課規則（給 MIT 學生）**：沒有考試；lab 個人完成，期末專題分組（提案、海報、報告）；先修 6.191 Computation Structures 與 6.390 Intro to Machine Learning。

## 安裝與使用方式

自學的人直接從課程頁照順序看影片、開 Colab 做 lab。往期（2023、2024 秋）頁面也還在，影片與 lab 版本略有不同，可以互相補。

想對照 AWQ 實作時：

```bash
git clone https://github.com/mit-han-lab/llm-awq
cd llm-awq
conda create -n awq python=3.10 -y && conda activate awq
pip install -e .
cd awq/kernels && python setup.py install   # W4A16 CUDA kernel
```

量化流程、預先算好的 AWQ 搜尋結果（model zoo）與 TinyChat 範例見 repo README 與 `scripts/`、`tinychat/`。需要 NVIDIA GPU（也支援 Jetson Orin）。

## 適用情境

- 想有系統地學模型壓縮與高效推論（剪枝、量化、NAS、蒸餾）的工程師或研究生。
- 要把 LLM／VLM 量化後部署到筆電、邊緣裝置，想先搞懂原理的人。
- 想看 AWQ、TinyChat 這類方法從論文到 CUDA kernel 怎麼實作的人。
- 做 TinyML、微控制器上跑模型的人（MCUNet、TinyEngine 章節）。

## 授權與成本

- 課程錄影、投影片、lab 免費觀看與下載，但**沒有標示開放授權**（頁尾僅 *Copyright © MIT Han Lab*），轉載或重用前要先確認。
- llm-awq 為 **MIT** 授權。
- Lab 用 Colab 免費資源即可起步；跑 llm-awq 需要自己的 NVIDIA GPU。

## 限制與注意事項

- 先修要求不低：需要計算機結構與機器學習基礎，官方定位博士班程度。
- 2026 秋季部分講次（章節頁、客座講座、L22 分散式訓練 Part II）查詢當下沒有影片連結。
- 直播、office hour、作業批改只給 MIT 修課學生。
- 教材為英文。
- llm-awq 最後一次推送是 2025-07，屬研究程式碼；實際部署多半改用已整合 AWQ 的 vLLM、TensorRT-LLM、Hugging Face transformers 等。
- 網路上的二手介紹（例如使用者附的 aiposthub 文章）有過時或不正確的細節，以官方課程頁為準。

## 相關工具

- [AutoAWQ](https://github.com/casper-hansen/AutoAWQ)：第三方 AWQ 實作，較容易套用到新模型。
- [QServe](https://github.com/mit-han-lab/qserve)：同實驗室的大規模 LLM 量化服務系統。
- [Train LLM From Scratch](Train-LLM-From-Scratch.md)：本清單另一個從原理動手學 LLM 的資源，偏訓練。
- [The Ultimate MoE Training Handbook](MoE-Training-Handbook.md)：偏大規模訓練與部署。

## 資料來源

- https://hanlab.mit.edu/courses/2026-fall-65940
- https://hanlab.mit.edu/course
- https://hanlab.mit.edu/courses/2024-fall-65940
- https://github.com/mit-han-lab/llm-awq
- https://arxiv.org/abs/2306.00978
- https://www.aiposthub.com/mit-65940-tinyml-efficient-ai-free-course-guide-20261201/
