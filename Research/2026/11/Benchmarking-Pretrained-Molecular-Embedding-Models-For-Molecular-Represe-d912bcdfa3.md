---
title: "Benchmarking Pretrained Molecular Embedding Models For Molecular Representation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.06199"
tags: ["分子嵌入", "ECFP", "基准测试"]
---

# Benchmarking Pretrained Molecular Embedding Models For Molecular Representation Learning

系统评测28个预训练分子嵌入模型，发现多数神经模型未超过ECFP指纹基线。

[阅读原文](https://arxiv.org/abs/2508.06199)

## 内容

arXiv:2508.06199v5 Announce Type: replace-cross
Abstract: Pretrained molecular embedding models spanning graph neural networks, text transformers, and hybrid architectures have been widely used in drug discovery, yet no large-scale, rigorous comparison of their representations existed. We evaluated 28 models across 25 classification datasets under a controlled framework using hierarchical Bayesian Bradley-Terry statistical testing. All neural models except CheMeleon failed to outperform the classical ECFP count fingerprint; CheMeleon was the only model rated as better. However, further testing on external validation datasets, based on scaffold cross-validation and a Bayesian hierarchical correlated t-test, revealed no definite advantage of either embedding method. As a practical takeaway, we recommend evaluating both ECFP fingerprints and CheMeleon embeddings in novel QSAR/QSPR studies. Overall, in the context of all neural networks evaluated, these results also challenge the perceived progress in molecular representation learning and highlight the need for rigorous evaluation standards in the field.
