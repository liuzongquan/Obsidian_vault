---
title: "It Just Takes Two: Scaling Amortized Inference to Large Sets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.07972"
tags: ["摊销推断", "Deep Set", "大集合"]
---

# It Just Takes Two: Scaling Amortized Inference to Large Sets

提出在至多两个样本上训练均值池化Deep Set，使神经后验估计可扩展到数千样本集合。

[阅读原文](https://arxiv.org/abs/2605.07972)

## 内容

arXiv:2605.07972v2 Announce Type: replace-cross
Abstract: Neural posterior estimation has emerged as a powerful tool for amortized inference, with growing adoption across scientific and applied domains. In many of these applications, the conditioning variable is a set of observations whose elements depend not only on the target but also on unknown factors shared across the set. Optimal inference therefore requires treating the set jointly, which in turn requires training the estimator at the deployment set size -- a regime where memory and compute quickly become prohibitive. We introduce a simple, theoretically grounded strategy that decouples representation learning from posterior modeling. Our method trains a mean-pool Deep Set on sets of size at most two, producing an encoder that generalizes to arbitrary set sizes. The inference head is then finetuned on pre-aggregated embeddings, making training cost essentially independent of the deployment set size N. Across scalar, image, multi-view 3D, molecular, and high-dimensional conditional generation benchmarks with N in the thousands, our approach matches or outperforms standard baselines at a fraction of the compute.
