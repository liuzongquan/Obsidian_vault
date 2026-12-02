---
title: "Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40712"
tags: ["向量检索", "图索引", "OOD查询"]
---

# Adapting Graph Construction with Learned Matrices for Cross-Modal Vector Search

提出Matrix图索引校准构建距离，OOD向量检索吞吐最高达SOTA的2.97倍。

[阅读原文](https://arxiv.org/abs/2611.40712)

## 内容

arXiv:2611.40712v2 Announce Type: replace-cross
Abstract: Recent advances in multimodal retrieval-augmented generation (RAG) have increased the demand for efficient out-of-distribution (OOD) vector search, in which query and base vectors follow different distributions. Mainstream graph-based indexes perform well for in-distribution (ID) queries but often require substantially more distance computations for OOD queries to achieve the same recall. Despite using historical queries to improve graph construction, existing OOD indexes still lead to inefficient search paths. In this paper, we propose Matrix, a graph-based index that calibrates construction distances by matching the second moments of distance differences induced by base vectors and OOD queries. We derive a unique symmetric positive definite solution and prove that paired transformations preserve the original distances between queries and base vectors. To efficiently reach scattered nearest neighbors, we learn a binary tree from historical OOD queries and their nearest neighbors to quickly select suitable entry vertices. Extensive experiments on four real-world OOD datasets show that, at matched Recall@100, Matrix achieves up to 2.97x the throughput of the fastest state-of-the-art OOD index and up to 43% fewer distance computations than the baseline with the lowest count, while maintaining a modest index cost. With only 1/40 as many historical queries, Matrix outperforms all evaluated baselines on LAION.
