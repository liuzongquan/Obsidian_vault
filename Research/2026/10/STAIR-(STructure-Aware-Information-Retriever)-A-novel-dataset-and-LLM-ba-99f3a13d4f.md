---
title: "STAIR (STructure Aware Information Retriever): A novel dataset and LLM based retriever for document structure augmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.03874"
tags: ["STAIR", "目录结构检索", "SearchTome"]
---

# STAIR (STructure Aware Information Retriever): A novel dataset and LLM based retriever for document structure augmentation

提出基于目录结构的检索系统STAIR并发布SearchTome基准，Recall@1达82.6%超DSI与BM25。

[阅读原文](https://arxiv.org/abs/2609.03874)

## 内容

arXiv:2609.03874v2 Announce Type: replace
Abstract: Retrieval Augmented Generation (RAG) is a key component for generating accurate and hallucination free answers using Large Language Models (LLMs). LLMs are improving at handling long context, but still suffer from "lost in the middle" problem. Thus, precise and accurate retrieval is important. Current retrievers chunk long context into length-based manageable chunks - in the process throwing away rich and informative semantic global structure in the corpus. We introduce a novel retrieval system STAIR that empowers an LLM to exploit global structure in a corpus such as a Table of Contents (ToC) to efficiently store and retrieve information from its model parameters. Our thorough and careful ablation studies with a finetuned Differentiable Search Index (DSI) system show that ToC helps build a low hallucination (less than 0.05%) generative Information Retrieval (IR) system and can generalize to examples where very few training samples are available. To further research in this novel direction of ToC based retrieval we release SearchTome - a diverse benchmark created from 18 books across 6 diverse domains to further research in this novel direction. STAIR achieves a high Recall@1 score of 82.6% on SearchTome as compared to DSI (76.9%), where the difference is found to be statistically significant. STAIR easily beats other strong baselines such as BM25 (59.5%), DPR (68.7%) and out-of-the-box Mistral (13.8%).
