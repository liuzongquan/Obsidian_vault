---
title: "OpenAttention: One Percent Is Enough with Tail Proxies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30951"
tags: ["OpenAttention", "稀疏注意力", "1%读取"]
---

# OpenAttention: One Percent Is Enough with Tail Proxies

提出OpenAttention，用聚类与误差门控加计数感知均值代理处理未读尾部，Llama-3.1-8B在1%读取下保留99%稠密精度，解码快10倍。

[阅读原文](https://arxiv.org/abs/2610.30951)

## 内容

arXiv:2610.30951v1 Announce Type: cross
Abstract: Sparse attention reads only a small subset of the key-value cache, and how to treat the unread tail remains a key challenge. Discarding the tail biases the output, and sampling it as previous approaches do fails at reads of 5% and below, where the tail likely holds heavy hitters the selector missed. Our key observation is that the simplest possible proxy, one token that folds the entire tail into its count-aware mean, already yields lower output error than a sample at every read behind a practical selector. We further show in closed form that at low reads sampling nearly doubles the weight error of discarding while a single proxy stays below it. Building on these findings, we explore approximating the dense attention distribution with a few proxies that target the tail. We propose OpenAttention, a pipeline of clustering, ErrorGate and top-k selection followed by a count-aware mean proxy. To implement clustering and selection both efficiently and effectively, we design training-free Query-Geometry Clustering (QGC) and a Query-Geometry Selector (QGS), which compress the keys while respecting the query directions. Additionally, unlike prior methods that rank clusters by centroid alone, ErrorGate allocates the exact read by the estimated weight error of each cluster. On RULER-32K HARD with Llama-3.1-8B, OpenAttention retains 99% of dense accuracy at a 1% read. It also achieves state-of-the-art accuracy across models, context lengths and datasets. Our customized attention kernel, OpenAttention.flash, runs the decode attention stage 10$\times$ faster than dense attention at a 1% read.
