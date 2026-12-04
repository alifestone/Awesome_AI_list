# Hugging Face Diffusion Models Course

- **分類**：學習資源 / 課程 / 教材
- **連結**：https://github.com/huggingface/diffusion-models-class
- **線上課程頁**：https://huggingface.co/learn/diffusion-course/unit0/1

## 原清單說明

（使用者新增，無原清單說明。使用者附上的介紹文：https://www.aiposthub.com/hugging-face-diffusion-course-free-stable-diffusion-guide-20261201/）

> **查證結果**：Hugging Face 官方的免費擴散模型課程，作者是 Jonathan Whitaker（現於 answer.ai）與 Lewis Tunstall（Hugging Face），2022-11 至 2023-01 陸續發布，課程頁的引用格式寫的是「The Hugging Face Diffusion Models Course, 2022」。查閱時（2026-12-04）GitHub 約 4.4 千星、499 forks，Apache-2.0；2026 年的 commit 都是 CI／文件建置的維護與修正失效圖片，課程內容本身停在 2022–2023 年。
>
> 介紹文（aiposthub，2026-12-01）大方向正確，但有幾處與官方不符或無法查證：
> - 說 Hugging Face Learn 對這門課發結業證書：官方 FAQ 寫的是目前**沒有**證書。
> - 說課程只有英文：repo README 列了社群翻譯的中文（簡體）、日文、韓文版。
> - 說作者包含「開源擴散模型的核心開發者」：官方只列 Whitaker 與 Tunstall。
> - 說第 4 單元教 LoRA：repo 的第 4 單元是 DDIM inversion 與音訊擴散兩個 notebook，加上研究方向的文字導讀；DreamBooth 在另外的 hackathon 資料夾，LoRA 沒有對應 notebook。
> - Colab T4 夠用、各週本機 VRAM 需求、四週時數規劃是文章自己的建議，官方沒寫（官方寫每單元約一週、每週 6–8 小時）。
>
> 介紹文說課程不涵蓋 SDXL、FLUX、影片擴散，這點正確，以下內容以 repo 與官方課程頁為準。

## 概述

這是一門從原理到 🤗 Diffusers 實作的擴散模型入門課：先理解加噪／去噪的訓練方式，從零寫一個小的擴散模型，再學微調與 guidance，最後拆解 Stable Diffusion 的各個元件（VAE、文字編碼器、UNet、scheduler）並自己組 pipeline。每個單元是一段理論導讀加上一到兩個 notebook，可以直接在 Colab 開。

適合想搞懂「文字生圖模型裡面到底在做什麼」的人；它教的是 2022 年那一代的方法（DDPM、DDIM、潛在擴散、classifier-free guidance），這些仍是理解後來 SDXL、DiT、flow matching 的基礎，但課程本身沒有寫到這些新架構。

## 核心功能／特色

- **理論＋動手並行**：每單元附論文與延伸影片連結，notebook 有 Colab 按鈕。
- **從零實作**：第 1 單元用少量程式碼自己寫 UNet 與訓練迴圈，對照 Diffusers 的 `DDPMPipeline`。
- **拆解 Stable Diffusion**：手動跑 VAE 編碼、CLIP 文字編碼、UNet 去噪迴圈與 CFG，並示範 img2img、inpainting、depth-to-image。
- **延伸主題**：DDIM inversion（用於影像編輯）、用 mel spectrogram 做音訊擴散；第 4 單元另以文字介紹蒸餾加速取樣、訓練技巧、影片、更多控制方式與新架構。
- **DreamBooth hackathon**：2022-12 至 2023-01 的活動資料夾，留有 DreamBooth 微調 notebook（活動早已結束）。
- **社群翻譯**：簡中、日文、韓文（社群維護，各自 repo）。

## 課程／教材結構

| 單元 | 內容 | Notebook |
|---|---|---|
| Unit 0 | 課程介紹 | — |
| Unit 1：Introduction to Diffusion Models | 擴散模型是什麼、加噪與去噪訓練 | `01_introduction_to_diffusers`、`02_diffusion_models_from_scratch` |
| Unit 2：Fine-Tuning, Guidance and Conditioning | 在新資料上微調、用 loss 引導生成（顏色、CLIP）、類別條件模型 | `01_finetuning_and_guidance`、`02_class_conditioned_diffusion_model_example`，附 `finetune_model.py` |
| Unit 3：Stable Diffusion | 潛在擴散、文字條件、classifier-free guidance、超解析／inpainting／depth 等條件 | `01_stable_diffusion_introduction` |
| Unit 4：Going Further | 蒸餾、訓練改進、控制與編輯、影片、音訊、新架構（以文字導讀為主） | `01_ddim_inversion`、`02_diffusion_for_audio` |
| Hackathon | DreamBooth 微調活動 | `dreambooth` |

先修：Python 要熟，具備深度學習與 PyTorch 基礎。上傳模型到 Hub 需要免費的 Hugging Face 帳號。

## 安裝與使用方式

最簡單是從線上課程頁或 repo 的各單元 README 點 Colab 按鈕直接跑。想在本機跑：

```bash
git clone https://github.com/huggingface/diffusion-models-class
cd diffusion-models-class
pip install diffusers transformers accelerate datasets torchaudio ftfy
jupyter lab   # 依序開 unit1/ … unit4/ 的 notebook
```

notebook 開頭的 `pip install -U` 會裝最新版套件，而程式碼是 2022 年寫的，遇到 API 變動要自己對照目前的 Diffusers 文件修改（見下方注意事項）。

## 適用情境

- 想從原理理解擴散模型，而不只是會用 ComfyUI／WebUI 的人。
- 要讀 Diffusers 原始碼、自己改 pipeline 或 scheduler，需要先打好概念的人。
- 想動手訓練一個小的無條件或類別條件擴散模型當練習。
- 作為進一步學 SDXL、DiT、flow matching（FLUX、SD3 系列）前的基礎課。

## 授權與成本

- 課程內容與程式碼為 **Apache-2.0**（官方 FAQ 說明可再利用，需標示出處）。
- 完全免費；免費 Colab GPU 可以跑大部分 notebook。
- 沒有結業證書。
- 課程裡用到的預訓練模型各有自己的授權（Stable Diffusion 1.x 為 CreativeML OpenRAIL-M 等），商用前要另外確認。

## 限制與注意事項

- **內容停在 2022–2023**：教的是 UNet＋DDPM／DDIM 與 Stable Diffusion 1.x／2.x，沒有 SDXL、ControlNet、LoRA 訓練、DiT、flow matching、FLUX、影片生成模型的實作。README 的課表還寫著「January 2023 (TBC)」與「More information coming soon!」，之後沒有再新增單元。
- **部分 checkpoint 已經搬家或拿不到**：查閱時 `runwayml/*` 的模型已轉址到 `stable-diffusion-v1-5/*`；Unit 3 用到的 `stabilityai/stable-diffusion-2-1-base`、`stable-diffusion-2-depth`、`stable-diffusion-2-inpainting` 在 Hub 上未登入時已查不到，跑到那幾段要換成其他 checkpoint。`CompVis/stable-diffusion-v1-4` 仍可下載。
- **套件版本漂移**：notebook 沒有鎖版本，配新版 diffusers／transformers／huggingface_hub 可能出錯，遇到時對照目前的 Diffusers 文件修改。
- 報名表、Discord 頻道、hackathon 獎項都是當年的活動安排，現在自學用不到。
- 教材為英文；社群翻譯版本不一定跟得上原版修正。

## 相關工具

- [MIT 6.5940 EfficientML](MIT-6.5940-EfficientML.md)：第 17–18 講談擴散模型的加速與壓縮，可當這門課的進階延伸。
- [Hands-On Large Language Models](Hands-On-LLMs.md)：同樣是 Colab 動手的入門教材，主題是 LLM。
- [Diffusers 官方文件](https://huggingface.co/docs/diffusers)：學完後接 SDXL、FLUX、SD3、影片 pipeline 與 LoRA 訓練腳本。

## 資料來源

- https://github.com/huggingface/diffusion-models-class
- https://huggingface.co/learn/diffusion-course/unit0/1
- https://www.aiposthub.com/hugging-face-diffusion-course-free-stable-diffusion-guide-20261201/
