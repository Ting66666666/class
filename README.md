# NLP 自然語言處理 (115 S1) - 課程專案

本專案為 NLP 課程開發環境與實作練習區。

---

## 開發者資訊 (Developer Info)
* **學號**：[U12627007]
* **姓名**：[江俞廷]

## 硬體與環境狀態 (Environment Setup)
* **PyTorch 執行環境**：[請填寫您安裝的狀態：Windows CUDA 12.6 / Mac Default / Windows CPU]

---

## 課程任務清單 (Task Checklist)

### Week 2：開發環境與專案架構初始化
請在完成下列任務後，將 `[ ]` 改為 `[x]`：
- [x] 成功建立 GitHub 帳號並 Clone 本專案至本機端。
- [x] 成功建立 `.venv` 虛擬環境，並透過 `.gitignore` 隱藏底層檔案。
- [x] 成功於虛擬環境內安裝通用套件清單 (`requirements.txt`) 與專屬硬體版本的 PyTorch。
- [x] 更新本 README 文件，填寫學號、姓名與 PyTorch 環境狀態。
- [x] 成功使用 Git 完成 `commit` 並 `push` 同步至 GitHub 雲端。

### Week 4 / 8: Data Ingestion & Topology-Aware Chunking
- [x] **環境建置與版控防護**：更新 `.gitignore` 成功阻擋原始 PDF 與暫存 JSON，並保留 `.keep` 目錄結構。
- [x] **資料擷取與合併**：任務 1-A 頁首頁尾清除、1-B 雙語標題合併、1-C 雙語條文合併 (完成者分別打勾)。
  - [x] 1-A
  - [x] 1-B
  - [x] 1-C
- [x] **結構健全度 (Mechanical Sanity)**：
  - [x] 拓撲錨定率
  - [x] 運用「中位數 (Median)」計算文本長度。
- [x] **語意品質 (Semantic Quality)**：
  - [x] (選修) 成功計算 Shannon Information Entropy (夏農資訊熵)，比較 Cleaned 與 Raw 資料的中位數資訊熵。
- [x] **觀測儀表板與報告**：
  - [x] 成功繪製 4 拼圖資料觀測儀表板 (4-Panel Dashboard)。
  - [x] 成功將核心評估指標匯出為根目錄下的 `metrics.json`。
  
### Week 10: Keyword vs Semantic Retrieval（關鍵字檢索 vs 語意檢索）
- [x] **環境設定**：完成 `10_setup.ipynb`，安裝 `jieba`、`rank_bm25`、`scikit-learn`、`sentence-transformers`，並更新 `requirements.txt` 與 `.gitignore`（`models/`、`data/embeddings/` 不上傳）。
- [x] **關鍵字檢索 (Keyword Retrieval)**：
  - [x] 用 jieba 斷詞，實作 TF-IDF 檢索。
  - [x] 1-B 實作 BM25 檢索（`search_bm25`）。
- [x] **語意檢索 (Semantic Retrieval)**：
  - [x] 2-A 實作 cosine 相似度。
  - [x] 2-B 用句向量模型 `BAAI/bge-small-zh-v1.5` 實作語意檢索（`search_dense`）。
- [x] **檢索比較**：用 10 個校規問題人工判斷 hit@3，並自行設計 2 個問題。

  | 方法 | 全部 | 用詞相同 | 換句話說 |
  |---|---|---|---|
  | TF-IDF | 0.4 | 0.8 | 0.0 |
  | BM25 | 0.5 | 1.0 | 0.0 |
  | Dense | 0.8 | 1.0 | 0.6 |

  結論：用詞相同時三種方法都不錯；口語、換句話說時，語意檢索明顯比較好。
- [x] **新增的檔案**：
  - [x] `notebooks/10_setup.ipynb`：課前設定。
  - [x] `notebooks/10_vector_similarity.ipynb`：本週作業（保留輸出）。
  - [x] `week10_retrieval_comparison.json`：檢索比較結果。
  - [x] `AI_USAGE.md` 新增 Week 10 段落。

  ### Week 12: Chunking Strategies & Vector Index
- [x] **依結構切塊**：執行 `src/rechunk_v2.py`，產生 `data/processed_v2/`（策略 C、D）
- [x] **固定長度 + 重疊**：完成 `fixed_chunks`（策略 B）
- [x] **向量索引**：儲存 `data/embeddings/week12_v2_emb.npy`（策略 D，第 14 週使用）
- [x] **自動評估**：完成 `hit_at_k`、`topk_chars`，比較 4 種策略
  | 策略 | hit@3 | hit@5 |
  |---|---|---|
  | A 第8週 |  |  |
  | B 固定長度+重疊 |  |  |
  | C 依條文(無標題) |  |  |
  | D 依條文+標題 |  |  |
- [x] **自己出題**：2 題，看 A、B、D 的排名
- [x] (選做) 改一個設定再比較一次
- [x] 所有 `✅` 檢查都通過，notebook **保留輸出**並存檔
- [x] 反思 3 題已作答
- [x] `week12_retrieval_eval.json` 已產生
- [x] `src/rechunk_v2.py` 在專案裡
- [x] `.gitignore` 已更新（第 0 節自動完成；`git status` 中**不應該**出現 `data/processed_v2/`）
- [x] `README.md` 已新增 **Week 12** 任務清單與 hit@k 表格
- [x] `AI_USAGE.md` 已新增 **Week 12** 段落
- [x] commit & push，並**打開 GitHub 網頁確認**

### Week 14: RAG Pipeline
- [x] **檢索 R**：retrieve，用第 12 週的索引（策略 D）取前 5 名
- [x] **組合提示 A**：build_prompt，只送中文 embed_text
- [x] **生成 G**：Groq openai/gpt-oss-120b，引用條號、找不到就說找不到
- [x] **11 題測試**：答對 6 / 8（自動檢查；Q08 是模型自己補的內容，根據條文實際答對 5 / 8），校規沒有時說找不到 3 / 3
- [x] **自己出 3 題並親自查證**
- [ ] （自學，12/27 前）Streamlit 網頁介面 app/app.py
