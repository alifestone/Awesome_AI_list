# OpenVINO

- **分類**：推論與訓練引擎 / 推論工具組（Intel 官方，最佳化並部署 AI 模型到 CPU、Intel GPU、NPU）
- **連結**：https://github.com/openvinotoolkit/openvino
- **官網／文件**：https://docs.openvino.ai

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Intel 官方開源專案，Apache-2.0。repo 2018-10-15 建立，截至 2026-12-02 約 1.34 萬星、4 千 fork，最新版 2026.5.0（2026-11-30），每天都有 commit。Intel 官網的 OpenVINO 頁面直接連到這個 repo，PyPI 套件 `openvino` 的維護者是 `openvino@intel.com`。
>
> **安全檢查（2026-12-02，commit `c890661`）**：沒有發現惡意程式。檢查項目與結果：
> - **來源**：最近的 commit 大多來自 `@intel.com` 帳號，少數是外部貢獻者的 PR；git 子模組全部指向知名上游（oneDNN、ONNX、protobuf、pybind11、zlib、Khronos OpenCL、ARM ComputeLibrary 等）或 openvinotoolkit 自己的 fork。
> - **混淆程式碼**：沒有 base64／zlib 解碼後 `exec`／`eval`，也沒有寫死的 IP 位址。
> - **pipe-to-shell**：只出現在 CI 用的 Dockerfile，安裝的是官方 nvm（`raw.githubusercontent.com/nvm-sh/nvm`），一般使用者不會執行。
> - **二進位檔**：`.bin` 是測試／範例用的模型權重；`intel_npu_blobs/*.blob` 是 NPU 相容性測試用的已編譯模型，不是可執行程式。
> - **建置時下載**：CMake 從 GitHub 抓 node-api-headers、node-addon-api（都附 SHA256）與 `intel/graph-compiler`（釘在固定 commit）。
> - **npm 套件 `openvino-node`**：`postinstall` 會從 Intel 官方的 `storage.openvinotoolkit.org` 下載 runtime 二進位檔。
> - ⚠️ **預設開啟遙測**：模型轉換工具 `ovc` 透過 `openvino-telemetry` 把匿名使用統計送到 Google Analytics 4（ID `G-W5E9RNLD4H`），不會跳出同意視窗，要自己關。README 與官方文件都有寫明。關閉方式見下方。
>
> 檢查是用淺層 clone 做靜態掃描，沒有實際建置或執行，也沒有檢查子模組內容與官方預編譯套件。

## 概述

OpenVINO 是 Intel 的開源推論工具組：把 PyTorch、TensorFlow、ONNX、TensorFlow Lite、PaddlePaddle、JAX/Flax 訓練好的模型轉成 OpenVINO 格式（不必保留原框架），再針對 CPU（x86、ARM）、Intel 內顯／獨顯與 Intel NPU 最佳化後執行。用途涵蓋電腦視覺、語音辨識、NLP，以及 LLM、VLM、文生圖等生成式 AI。

生成式 AI 另有 [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai) 函式庫，把 LLM／VLM／Whisper／擴散模型等常見流程包好；模型壓縮由 [NNCF](https://github.com/openvinotoolkit/nncf) 負責；要開 API 服務用 [OpenVINO Model Server](https://github.com/openvinotoolkit/model_server)。

## 核心功能／特色

- **多框架輸入**：`ov.convert_model()` 直接吃 PyTorch／TensorFlow 物件或 ONNX 檔；Hugging Face 的 transformers、diffusers 模型可透過 [Optimum Intel](https://github.com/huggingface/optimum-intel) 載入。
- **多種硬體**：同一份模型在 CPU、GPU、NPU 上執行，可用 AUTO、HETERO 等模式自動挑裝置或拆分。
- **多語言 API**：C++、Python、C、Node.js。
- **生成式 AI（2026.5）**：支援 Qwen3.5、Gemma 4、MiniCPM、LFM3 等新模型；MTP、DFlash 推測解碼加 prefix caching；Gemma 4 音訊輸入；預覽版 GGUF 前端，可直接讀只有 GGUF 格式的模型。
- **壓縮**：NNCF 提供 INT8 量化、4-bit／3-bit 權重壓縮（3-bit 為預覽）。
- **整合**：ONNX Runtime 的 OpenVINO Execution Provider、`torch.compile` 後端、ExecuTorch、vLLM（vllm-openvino）、Keras 3、LangChain、LlamaIndex。

## 技術架構或運作原理

核心是 C++ runtime：前端（frontend）把各框架的模型讀成 OpenVINO 的中間表示（IR，`.xml` 描述圖結構＋`.bin` 權重），經過圖最佳化後交給各裝置的 plugin 編譯執行。CPU plugin 底層用 oneDNN，至少需要 AVX2；GPU plugin 走 OpenCL（Core Ultra Series 3 之後將預設改用 Level Zero）；NPU plugin 對應 Intel Core Ultra 內建的 NPU。

## 安裝與使用方式

```bash
pip install -U openvino           # 核心 runtime（Python 3.11 以上；2026.5 起不再支援 3.10）
pip install -U openvino-genai     # 要跑 LLM／VLM 時再加
```

也可用 conda-forge、Homebrew、npm（`openvino-node`）、APT／YUM 或 Docker 安裝。

```python
import openvino as ov
import torch, torchvision

model = torchvision.models.shufflenet_v2_x1_0(weights="DEFAULT")
ov_model = ov.convert_model(model, example_input=torch.randn(1, 3, 224, 224))
compiled = ov.Core().compile_model(ov_model, "CPU")   # 或 "GPU"、"NPU"、"AUTO"
```

**關閉遙測**（建議裝好就做）：

```bash
opt_in_out --opt_out              # 寫入同意檔 ~/intel/openvino_telemetry
# 或
export OPENVINO_TELEMETRY_OPTOUT=1
```

入門範例可看 [OpenVINO Notebooks](https://github.com/openvinotoolkit/openvino_notebooks)（LLM 聊天機器人、YOLO、文生圖、Whisper 等）。

## 適用情境

- 有 Intel CPU、內顯、Arc 獨顯或 Core Ultra NPU，想讓模型跑得更快的人。
- 沒有 NVIDIA GPU，想在筆電或迷你主機上本機跑 LLM、Whisper、YOLO。
- 要把模型部署到邊緣裝置或工業電腦，希望不依賴原訓練框架。
- 已在用 ONNX Runtime、vLLM、Hugging Face，想換成 Intel 硬體加速的後端。

## 授權與成本

- **Apache-2.0**，免費。
- 模型權重依各自授權。

## 限制與注意事項

- ⚠️ `ovc` 預設送匿名使用統計到 Google Analytics，需手動 opt-out（見上方）；在 CI 或容器裡用時，可直接設 `OPENVINO_TELEMETRY_OPTOUT=1`。
- GPU、NPU 加速只支援 Intel 硬體；NVIDIA、AMD GPU 不適用。
- CPU plugin 至少需要 AVX2；Python 需 3.11 以上。
- API 變動頻繁：2026 年移除了 `openvino.runtime` 命名空間、NNCF 3.0 移除多個舊方法，舊教學的程式碼可能跑不動。
- 新模型支援常先以「early release／preview」形式出現，NPU 支援的模型比 CPU／GPU 少。

## 相關工具

- [OpenVINO GenAI](https://github.com/openvinotoolkit/openvino.genai)：生成式 AI 流程函式庫。
- [NNCF](https://github.com/openvinotoolkit/nncf)：模型壓縮。
- [OpenVINO Model Server](https://github.com/openvinotoolkit/model_server)：模型服務，支援 OpenAI 相容 API。
- [Optimum Intel](https://github.com/huggingface/optimum-intel)：在 Hugging Face API 裡用 OpenVINO。
- [Janas](Janas.md)：本清單另一個支援 Intel Core Ultra NPU 的本地推論引擎。

## 資料來源

- https://github.com/openvinotoolkit/openvino
- https://github.com/openvinotoolkit/openvino/releases/tag/2026.5.0
- https://github.com/openvinotoolkit/telemetry
- https://docs.openvino.ai
- https://pypi.org/project/openvino/
- https://www.intel.com/content/www/us/en/developer/tools/openvino-toolkit/overview.html
