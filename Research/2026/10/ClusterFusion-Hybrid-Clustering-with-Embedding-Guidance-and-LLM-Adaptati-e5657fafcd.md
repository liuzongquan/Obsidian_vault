---
title: "ClusterFusion: Hybrid Clustering with Embedding Guidance and LLM Adaptation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.04350"
tags: ["ClusterFusion", "文本聚类", "LLM"]
---

# ClusterFusion: Hybrid Clustering with Embedding Guidance and LLM Adaptation

ClusterFusion以LLM为聚类核心、嵌入方法为引导，在三个公开基准与两个新领域数据集上取得SOTA。

[阅读原文](https://arxiv.org/abs/2512.04350)

## 内容

arXiv:2512.04350v2 Announce Type: replace
Abstract: Text clustering is a fundamental task in natural language processing, yet traditional clustering algorithms with pre-trained embeddings often struggle in domain-specific contexts without costly fine-tuning. Large language models (LLMs) provide strong contextual reasoning, yet prior work mainly uses them as auxiliary modules to refine embeddings or adjust cluster boundaries. We propose ClusterFusion, a hybrid framework that instead treats the LLM as the clustering core, guided by lightweight embedding methods. The framework proceeds in three stages: embedding-guided subset partition, LLM-driven topic summarization, and LLM-based topic assignment. This design enables direct incorporation of domain knowledge and user preferences, fully leveraging the contextual adaptability of LLMs. Experiments on three public benchmarks and two new domain-specific datasets demonstrate that ClusterFusion not only achieves state-of-the-art performance on standard tasks but also delivers substantial gains in specialized domains. To support future work, we release our newly constructed dataset and results on all benchmarks.
