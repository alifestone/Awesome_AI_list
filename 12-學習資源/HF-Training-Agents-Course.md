# Hugging Face Training Agents Course

- **分類**：學習資源 / 課程 / 教材
- **連結**：https://huggingface.co/learn/training-agents-course/unit0/introduction
- **GitHub**：https://github.com/huggingface/training-agents-course

## 原清單說明

（使用者新增，無原清單說明。）

> **查證結果**：Hugging Face 官方的免費課程，主題是「語言模型如何被後訓練成 agent」，講師為 Hugging Face 的 ML 工程師 Sergio Paniego 與 Ben Burtenshaw。GitHub repo 建立於 2026-11-16，查閱時（2026-12-09）26 星、4 forks，Apache-2.0，最後 push 為 2026-12-08。課程頁寫明 **Unit 0–2 已上線，Unit 3–7 尚未推出**，會在 Hub 上的課程組織頁公告；頁面沒有寫正式發布日期。

## 概述

這門課教的是 agent 的「訓練」而不是「使用」：把一個小模型（Qwen3-1.7B）透過 SFT、蒸餾、強化學習（GRPO）逐步訓練成更會用工具解題的 coding agent，最後在多回合的 RL 環境與真實 harness 裡訓練。貫穿全課的例子是讓模型用 `run_python`（持續存在的 Python session）工具解 MBPP 程式題，分數是通過測試的比例。

和 Hugging Face 另一門 [Agents Course](https://huggingface.co/learn/agents-course)（教你用框架「組」agent）不同，這門課站在模型訓練那一側：什麼是 trajectory、trace、rollout、reward，怎麼從 agent 執行紀錄做資料集，怎麼只對 assistant 回合算 loss，怎麼用 RL 讓模型從自己的嘗試中學習。

## 核心功能／特色

- **全部跑在 HF Jobs 上**：每個動手練習都是一支腳本，送到 Hugging Face 的雲端 Jobs 執行，本機不需要 GPU；訓練曲線用 Trackio 看。
- **先量基線再訓練**：Unit 1 先評估 Qwen3-1.7B 在 MBPP 上的原始表現，之後每個單元都和基線比較。
- **用真實的 agent trace 做 SFT**：Unit 2 拿 Qwen3-32B 在 MBPP 訓練題上的執行紀錄，只保留全部測試通過的，以 TRL `SFTTrainer` 做 completion-only（只算 assistant 回合）微調。
- **由淺入深的方法線**：SFT → on-policy 蒸餾 → GRPO → 多回合 RL 環境 → 非同步 RL 與每個 rollout 一個沙箱。
- **兩級證書**：完成 Unit 4 可拿 Fundamentals 證書，完成期末專題拿 Final 證書，都由課程自動評估提交的模型。
- **每個動手頁都附預期輸出與數字**：不想花錢跑 Jobs 也能照著讀完。

## 課程／教材結構

| 單元 | 內容 | 狀態 |
|---|---|---|
| Unit 0：Welcome | 安裝 `hf` CLI 與課程腳本、跑第一個 HF Jobs 任務、在 Trackio 看訓練曲線 | 已上線 |
| Unit 1：Foundations | 從回應到軌跡、名詞（model、scaffolding、harness、environment、rollout、trajectory、trace、reward、trainer）、拆解 agent trace、評估 agent、量測 Qwen3-1.7B 在 MBPP 的基線 | 已上線 |
| Unit 2：SFT on agent traces | trace 資料集、TRL `SFTTrainer`、只訓練 assistant 回合、用 Qwen3-32B 的 trace 微調後與基線比較 | 已上線 |
| Unit 3：Distillation | 從老師模型的 token 或機率學習，動手做 on-policy 蒸餾 | 尚未推出 |
| Unit 4：RL with GRPO | 用模型自己答案的分數學習，動手做 GRPO；完成後可拿 Fundamentals 證書 | 尚未推出 |
| Unit 5：RL environments | 多回合 GRPO，Qwen3.5-2B 回答資料檔相關問題的資料分析任務 | 尚未推出 |
| Unit 6：Harnesses and scale | 非同步訓練、每個 rollout 一個沙箱、透過真實 agent 的 harness 訓練；兩張 GPU 的非同步 GRPO | 尚未推出 |
| Unit 7：Final project | 用任一課程方法把 Qwen3.5-2B 訓練在資料分析任務上，提交取得 Final 證書 | 尚未推出 |

每個單元另有 Quiz 與選讀的 Advanced 頁。官方建議每週 4–6 小時、大約一週一單元，含專題約兩個月。

先修：了解 LLM 怎麼運作（微調經驗有幫助但非必要，課程連到 LLM Course 的微調與推理章節）、會 Python 與命令列、免費的 Hugging Face 帳號。

## 安裝與使用方式

照 Unit 0 的 Setup 頁安裝 `hf` CLI 與課程腳本，登入帳號後用 HF Jobs 送出第一個測試任務（CPU，費用不到 $0.01）：

```bash
pip install -U huggingface_hub   # 提供 hf CLI
hf auth login
# 之後依各單元頁面的指令，用 hf jobs 送出評估／訓練腳本
```

課程文字、quiz 與 Hub 上的 trace 資料集都可以免費看；真的要跑訓練需要在 HF 帳號儲值 Jobs 額度。

## 適用情境

- 已經會用 agent 框架，想知道模型端怎麼被訓練成「會用工具」的人。
- 想動手體驗 SFT、蒸餾、GRPO 在 agent 任務上的差別，但手邊沒有 GPU。
- 打算用 TRL 對自己的小模型做 agent 化後訓練，想要一套有評估流程的範本。
- 想拿 Hugging Face 官方的 agent 訓練證書。

## 授權與成本

- 課程 repo 為 **Apache-2.0**；課程免費、英文。
- 計算費用由 HF Jobs 計價，課程頁估計 Unit 1–6（含評估）合計約 **$21–22.50**：U1 約 $0.20、U2 約 $2.60（直接用官方發布的 trace 約 $0.90）、U3 約 $1.40、U4 $1.90–2.50、U5 $5.50–7、U6 約 $9（兩張 GPU）、期末專題約 $8–16.50；拿到 Fundamentals 證書約需 $6.50。實際金額依執行當下的 Jobs 價格而定。
- 證書：Fundamentals 需提交從 `Qwen/Qwen3-1.7B` 以 SFT、蒸餾或 GRPO 訓練的公開模型，在保留的 MBPP 題目上比基線至少高 0.03，且增益的 95% 信賴區間高於 0；約一小時出結果，每 24 小時最多評估三次。Quiz 不計入證書。

## 限制與注意事項

- **只完成一半**：查閱時只有 Unit 0–2 上線，蒸餾、GRPO、RL 環境、期末專題與兩種證書所需的單元都還沒推出，內容也可能再改。
- **跑練習要付費**：雖然不需要自己的 GPU，但動手部分全在 HF Jobs 上執行，要有付費額度；不付費只能閱讀。
- 綁 Hugging Face 生態系（TRL、HF Jobs、Trackio、Hub），換成其他訓練框架或雲端需要自己改寫腳本。
- 教材只有英文。
- repo 很新、星數少，社群討論在 Hugging Face Discord 的 #courses 頻道與 GitHub issues。

## 相關工具

- [Train LLM From Scratch](Train-LLM-From-Scratch.md)：用純 PyTorch 手寫 SFT、PPO／DPO／GRPO，可對照理解演算法本身。
- [Hugging Face Diffusion Models Course](HF-Diffusion-Models-Course.md)：同為 Hugging Face Learn 的官方課程。
- [AI Agents for Beginners](AI-Agents-for-Beginners.md)：從應用端入門 agent 設計模式，和本課的訓練端互補。
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)、[LLM Course](https://huggingface.co/learn/llm-course)：官方建議的前置／姊妹課程（本次未查證）。

## 資料來源

- https://huggingface.co/learn/training-agents-course/unit0/introduction
- https://huggingface.co/learn/training-agents-course/unit1/introduction
- https://huggingface.co/learn/training-agents-course/unit2/introduction
- https://huggingface.co/learn/training-agents-course/llms.txt
- https://api.github.com/repos/huggingface/training-agents-course
