---
title: "e-means: outperforming k-means (in one-tenth the epochs)"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09501"
tags: ["e-means", "聚类加速", "指数移动平均"]
---

# e-means: outperforming k-means (in one-tenth the epochs)

提出e-means聚类算法，在嵌入数据集上以0.7-1.6个epoch达到k-means 25轮损失，GPU加速12-102倍。

[阅读原文](https://arxiv.org/abs/2611.09501)

## 内容

arXiv:2611.09501v2 Announce Type: replace-cross
Abstract: Lloyd's k-means algorithm is a long-running standard for clustering, with applications in data analysis, retrieval, quantization and data curation. In this paper, we introduce an exponential moving average optimization procedure for k-means with mini-batch updates, powered by modern deep learning machinery and new insights. We also establish scaling laws on how decay rate and batch size impact final performance. This gives us a formulaic rule to fix them for multiple problem sizes and embedding datasets, without the need for any hyperparameter sweep. The resulting clustering algorithm, coined e-means, is much faster than Lloyd k-means and converges to lower losses, frequently even beating k-means++. On a wide array of embeddings datasets, it beats the loss of Lloyd k-means at 25 epochs in 0.7 to 1.6 epochs, which translates to 12-102x GPU wall-clock speedups compared to state-of-the-art k-means implementations. As an example, e-means partitions DINO10B, a dataset of 10 billion DINO embeddings, into 16 million clusters in only 1.5 epochs with approximate assignment, reaching a loss below Lloyd's at 25 epochs.
