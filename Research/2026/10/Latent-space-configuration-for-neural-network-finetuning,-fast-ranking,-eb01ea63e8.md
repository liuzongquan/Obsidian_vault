---
title: "Latent space configuration for neural network finetuning, fast ranking, and embedding dimensionality reduction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29295"
tags: ["潜空间配置", "top-K检索", "ArcFace"]
---

# Latent space configuration for neural network finetuning, fast ranking, and embedding dimensionality reduction

基于潜空间配置方法微调IResNet50并设计结构化潜空间检索算法，GPU上检索较穷举加速约3倍、CPU上40%。

[阅读原文](https://arxiv.org/abs/2610.29295)

## 内容

arXiv:2610.29295v1 Announce Type: cross
Abstract: Finding K most similar elements for a query in a large gallery of neural network (NN) embeddings is essential in various areas of computer science and industrial applications of artificial intelligence. This paper proposes search algorithms for structured latent spaces (LS) of NNs which allow to speed up top K item retrieval owing to O(1) complexity small candidate gallery subset search. ArcFace-pretrained IResNet50 models are finetuned using Latent Space Configuration (LSC) methodology to obtain new distribution of embeddings with desired geometric properties. Applying the proposed algorithms to embeddings obtained from finetuned models leads to several times speed-up over baseline exhaustive search. Specifically, we report up to 3 times speed-up on GPU and 40% speed-up on CPU compared to the baseline method GPU speed. These results are obtained for the original and reduced numbers of LS dimensions. The results show that LS dimensionality reduction allows to further accelerate the search and even improve rank-N metrics.
