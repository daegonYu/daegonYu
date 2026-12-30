<img src="https://cdn-uploads.huggingface.co/production/uploads/642b0c2fecec03b4464a1d9b/9uN5ypGY-GRGgakLs_s1o.png" width="600">

# 👋 Hi, I'm Daegon Yu

I'm an AI Engineer at Sionic AI, working on retrieval models.

My papers have been accepted at **EMNLP 2026** and **EACL 2027**, my Korean retrieval models have **8M+ downloads** on Hugging Face, and I contribute to **sentence-transformers**, **MTEB** and **Instruct.KR**.

[Website](https://daegonyu.github.io) · [Hugging Face](https://huggingface.co/dragonkue)

### 📄 Publications

- **[Is Position Bias in Dense Retrievers Built In—or Learned from Data?](https://arxiv.org/abs/2605.26578)** — EMNLP 2026 Main, equal contribution. Position-balanced training data cuts positional sensitivity by 57–87%.
- **[NOLLI: A Difficulty-Calibrated English-Korean Puzzle Benchmark](https://arxiv.org/abs/2608.04397)** — EACL 2027 Main. I built the generators and scorers for 8 of the 15 puzzle types.

### 🔧 Open source and community

- **[sentence-transformers](https://github.com/huggingface/sentence-transformers)** — extended the cached GIST loss from 1 to n hard negatives per query ([#2946](https://github.com/huggingface/sentence-transformers/pull/2946)), added margin-based filtering of in-batch false negatives ([#3299](https://github.com/huggingface/sentence-transformers/pull/3299)), and cached embeddings for hard negative mining ([#3338](https://github.com/huggingface/sentence-transformers/pull/3338)).
- **[MTEB](https://github.com/embeddings-benchmark/mteb)** — expanded the Korean benchmark from 6 to 20 tasks, including retrieval from 2 to 9 and the first NLI and clustering tasks ([#4870](https://github.com/embeddings-benchmark/mteb/pull/4870)).
- **[reranker-simple-benchmark](https://github.com/instructkr/reranker-simple-benchmark)** — a public benchmark for Korean rerankers, built with the [Instruct.KR](https://github.com/instructkr) community. There was no public benchmark for comparing Korean rerankers, so we made one that tests them under the same conditions: 9 datasets, 12,054 queries, 18 models.
- **[HAE-RAE Lab](https://github.com/HAE-RAE)** — member of this open Korean NLP research community, where we wrote the NOLLI paper together (EACL 2027 Main).

### 🤗 Models

**comsat-embed** — Korean and Japanese embedding models I develop at Sionic AI, also served as an API · [Tech blog](https://blog.sionic.ai/blog/comsat-embed.html)
- [sionic-ai/comsat-embed-ko-8b-preview](https://huggingface.co/sionic-ai/comsat-embed-ko-8b-preview) — **1st on MTEB Korean retrieval** (as of Jul 5, 2026)
- [sionic-ai/comsat-embed-ja-8b-preview](https://huggingface.co/sionic-ai/comsat-embed-ja-8b-preview) — **1st on JMTEB v2 retrieval** (as of Jul 5, 2026)
- [sionic-ai/comsat-embed-ja-0.3b-preview](https://huggingface.co/sionic-ai/comsat-embed-ja-0.3b-preview) — **1st on JMTEB v2 retrieval** among models up to 4B parameters (as of Jul 5, 2026)

**Korean retrieval models** — my open models for each stage of search
- [dragonkue/BGE-m3-ko](https://huggingface.co/dragonkue/BGE-m3-ko) — embedding, **1st on AutoRAG Korean** (as of Sep 17, 2024)
- [dragonkue/snowflake-arctic-embed-l-v2.0-ko](https://huggingface.co/dragonkue/snowflake-arctic-embed-l-v2.0-ko) — embedding, **1st on MTEB Korean retrieval** (as of Mar 7, 2025)
- [dragonkue/multilingual-e5-small-ko-v2](https://huggingface.co/dragonkue/multilingual-e5-small-ko-v2) — 0.1B embedding, **1st on MTEB Korean retrieval** among models up to 278M parameters (as of Jun 10, 2025)
- [dragonkue/multilingual-e5-small-ko](https://huggingface.co/dragonkue/multilingual-e5-small-ko) — 0.1B embedding, **1st on MTEB Korean retrieval** among models up to 118M parameters (as of May 11, 2025)
- [dragonkue/bge-reranker-v2-m3-ko](https://huggingface.co/dragonkue/bge-reranker-v2-m3-ko) — reranker, **1st on AutoRAG Korean** (as of Oct 16, 2024)
- [dragonkue/colbert-ko-0.1b](https://huggingface.co/dragonkue/colbert-ko-0.1b) — late interaction, **1st on AutoRAG Korean** (as of Jan 25, 2026)

<sub>Ranks are as of each model's upload date, among the models compared in its model card.</sub>

### 🛠️ Frameworks & Libraries
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HuggingFace-FFD54F?logo=huggingface&logoColor=black)
![sentence-transformers](https://img.shields.io/badge/sentence--transformers-blue)
![FlagEmbedding](https://img.shields.io/badge/FlagEmbedding-green)
![Unsloth](https://img.shields.io/badge/Unsloth-purple)
![DeepSpeed](https://img.shields.io/badge/DeepSpeed-0A66C2)
![FSDP](https://img.shields.io/badge/FSDP-lightblue)
