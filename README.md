
<img src="https://cdn-uploads.huggingface.co/production/uploads/642b0c2fecec03b4464a1d9b/9uN5ypGY-GRGgakLs_s1o.png" width="600">


# 👋 Hi, I'm working as a AI Engineer

I am interested in Retrieval Models

---

## 🏆 Achievements

### 🔧 Contributor to [sentence-transformers](https://github.com/huggingface/sentence-transformers)

- **Multi-negative training for `CachedGISTEmbedLoss`** — removed the single-negative limitation so GIST-style losses can train with multiple hard negatives per query, like `MultipleNegativesRankingLoss` — [PR #2946](https://github.com/huggingface/sentence-transformers/pull/2946)
- **Margin-based false-negative filtering for GIST losses** — added `absolute` / `percentage` margin strategies (inspired by NV-Retriever) that mask out negatives scoring too close to the positive, which stabilizes training at large batch sizes — [PR #3299](https://github.com/huggingface/sentence-transformers/pull/3299)
- **Embedding cache for `mine_hard_negatives()`** — query/corpus embeddings are cached and reused when the inputs are unchanged, so re-tuning mining parameters no longer re-encodes the whole corpus — [PR #3338](https://github.com/huggingface/sentence-transformers/pull/3338)

---

## 🤗 Models on Hugging Face

I publish Korean retrieval models on [huggingface.co/dragonkue](https://huggingface.co/dragonkue), covering the whole retrieval stack — dense bi-encoders for first-stage search, a cross-encoder reranker for second-stage scoring, and a late-interaction model for multi-vector retrieval.

**Dense bi-encoders (embedding)**
- [dragonkue/BGE-m3-ko](https://huggingface.co/dragonkue/BGE-m3-ko) — Korean-tuned `BAAI/bge-m3`
- [dragonkue/snowflake-arctic-embed-l-v2.0-ko](https://huggingface.co/dragonkue/snowflake-arctic-embed-l-v2.0-ko) — Korean-tuned `Snowflake/snowflake-arctic-embed-l-v2.0`
- [dragonkue/multilingual-e5-small-ko-v2](https://huggingface.co/dragonkue/multilingual-e5-small-ko-v2) / [multilingual-e5-small-ko](https://huggingface.co/dragonkue/multilingual-e5-small-ko) — lightweight Korean-tuned `intfloat/multilingual-e5-small` variants (v2 is the newer release)

**Reranker (cross-encoder)**
- [dragonkue/bge-reranker-v2-m3-ko](https://huggingface.co/dragonkue/bge-reranker-v2-m3-ko) — Korean-tuned `BAAI/bge-reranker-v2-m3`

**Late interaction (multi-vector)**
- [dragonkue/colbert-ko-0.1b](https://huggingface.co/dragonkue/colbert-ko-0.1b) — ColBERT-style model built on `skt/A.X-Encoder-base` with PyLate

---

## 🛠️ Skills

### Programming Languages
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

### Frameworks & Libraries
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HuggingFace-FFD54F?logo=huggingface&logoColor=black)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-blue)
![FlagEmbedding](https://img.shields.io/badge/FlagEmbedding-green)
![Unsloth](https://img.shields.io/badge/Unsloth-purple)
![LangChain](https://img.shields.io/badge/LangChain-orange)
![FSDP](https://img.shields.io/badge/FSDP-lightblue)

---
