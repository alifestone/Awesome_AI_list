# turbovec

- **分類**：RAG、知識庫與記憶 / 向量索引
- **連結**：https://github.com/RyanCodrai/turbovec

## 原清單說明

（使用者新增，來源為 The AI Engineering 的 LinkedIn 貼文，無原清單說明。）

> **查證結果**：用 Rust 寫、附 Python binding 的程式內（in-process）向量索引，實作 Google Research 的 TurboQuant，把每個向量壓成每維 2 或 4 bit，並直接在壓縮後的資料上用 SIMD 搜尋。不需訓練、可即時增刪。MIT。

## 概述

turbovec 是一個向量索引**函式庫**，不是資料庫服務。它的賣點是省記憶體：1000 萬筆 768 維 embedding 用 float32 存要 31 GB，turbovec 4-bit 約 4 GB。和 FAISS 的乘積量化（PQ）不同，它的 codebook 由數學推導而來，不依賴你的資料，所以沒有訓練步驟，新增向量後立刻可搜，也不必重建索引。

由 Ryan Codrai 開發。repo 於 2026-03 建立，查詢當下（2026-12-08）約 17.6k 顆星、1.5k forks，最新版 v1.1.2（PyPI，2026-10-06）。

## 核心功能／特色

- **壓縮**：4-bit 比 float32 小 7.8 倍，2-bit 小 15.5 倍。
- **搜尋快**：作者測試中，4-bit 比 FAISS `IndexPQFastScan` 快 3.8–5.1 倍，2-bit 快 1.8–2.5 倍（ARM 與 x86 皆測）。分段搜尋：先掃一個 bit plane，再對候選清單精確重算分數。
- **即時增刪**：單次 `add()` 約 8–22 µs；`remove(id)` 約 1.4–5.8 µs（FAISS 每次刪除要重排全部編碼，需 0.19–1.03 秒）。
- **自訂 id**：`IdMapIndex` 用你自己的 uint64 id，刪除後 id 不變。
- **過濾**：搜尋時傳入允許的 id 清單或 bitmask，kernel 會跳過被排除的向量。
- **增量持久化**：`sync(path)` 只寫入上次之後的變動，一次 fsync，任何時間點中斷都不會壞檔。
- **校正**：資料分佈偏離理論分佈時（低維、詞向量最明顯），可選擇用 `calibrate(sample)` 做一次校正。
- **框架整合**：可直接取代 LangChain、LlamaIndex、Haystack、Agno 內建的 in-memory vector store，介面與持久化方式相同。

## 技術架構或運作原理

1. 把每個向量正規化並記下長度。
2. 用同一個隨機正交矩陣旋轉所有向量，旋轉後每個座標的分佈與輸入無關、是已知的。
3. 每個座標用針對該分佈算好的 Lloyd-Max codebook 量化（2-bit 4 階、4-bit 16 階）並 bit-pack。
4. 搜尋時 query 只旋轉一次，用 SIMD 查表對 codebook 計分；每個向量存一個編碼時決定的純量，修正量化造成的內積偏差（來自 RaBitQ）。
5. x86 kernel 改編自 FAISS FastScan 的排列方式；AVX-512／AVX2 在執行時自動偵測，同一個 binary 可在不同 CPU 上跑。

## 安裝與使用方式

```bash
pip install turbovec            # Python 3.9+
cargo add turbovec              # Rust
pip install "turbovec[langchain]"   # 或 [llama-index]、[haystack]、[agno]
```

```python
import numpy as np
from turbovec import TurboQuantIndex, IdMapIndex

vectors = np.load("embeddings.npy").astype(np.float32)   # (n, dim)，必須是 float32

index = TurboQuantIndex(dim=1536, bit_width=4)
index.add(vectors)
scores, indices = index.search(vectors[:1], k=5)   # 分數是內積，要 cosine 請先正規化

index.sync("index.tv")                     # 之後再 sync 只寫入變動
index = TurboQuantIndex.load("index.tv")

ids_index = IdMapIndex(dim=1536, bit_width=4)
ids_index.add_with_ids(vectors, ids)       # ids: uint64 陣列
scores, found = ids_index.search(query, k=10, allowlist=np.array([1001, 1003], dtype=np.uint64))
ids_index.remove(1002)
```

## 適用情境

- RAG／agent 框架裡的 in-memory vector store 記憶體不夠時，直接替換掉。
- 筆電或邊緣裝置上做完全離線的本機檢索（搭配開源 embedding 模型）。
- 資料經常增刪、不想每次重新訓練或重建索引的應用。
- 在程式內做帶權限過濾的檢索（先用 SQL 或 ACL 篩出允許的 id，再搜尋）。

## 授權與成本

- **MIT**，免費。純 CPU 執行，不需 GPU。

## 限制與注意事項

- **暴力掃描**：每次搜尋掃過全部向量，成本隨資料量線性成長。作者的數字：10 萬筆在 8 核約 0.13–0.25 ms。數億筆又要求低延遲時，應在前面加 HNSW 或 IVF 索引。
- **有損**：OpenAI embedding 上，第一名結果和 float 精確結果一致的比例 4-bit 約 96–98%、2-bit 約 90–93%（一定落在前 8 名內）；GloVe 等低維向量損失更多（2-bit recall@1 只有 0.57）。上線前要用自己的資料驗證召回率。
- **不是伺服器**：沒有網路 API、replication 或多租戶。
- **維度限制**：維度必須是 8 的倍數，最大 16,384；bit 寬只有 2 和 4。
- 輸入必須是 2-D float32，其他型別會直接報錯。
- 效能數字都是作者自測（10 萬筆 OpenAI embedding 與 GloVe，GCP c4a／c3 機器），腳本與原始數據公開在 `docs/benchmarks.md`。

## 相關工具

- [AnythingLLM](AnythingLLM.md)、[RAG-Anything](RAG-Anything.md)：完整的 RAG 應用與框架；turbovec 只是其中的向量索引這一層。
- [Cognee](cognee.md)：預設向量庫是 LanceDB，屬於另一種（磁碟式、帶資料庫功能）的取捨。
- FAISS：Meta 的向量搜尋庫，功能更全（含 HNSW、IVF、GPU），turbovec 的比較對象（未另行收錄）。

## 資料來源

- https://github.com/RyanCodrai/turbovec （README、benchmark 表；查詢時約 17.6k 星，MIT）
- https://pypi.org/project/turbovec/ （v1.1.2，2026-10-06）
- https://arxiv.org/abs/2504.19874 （TurboQuant 論文，ICLR 2026）
- The AI Engineering 的 LinkedIn 貼文（https://lnkd.in/p/gX47wAEU）
