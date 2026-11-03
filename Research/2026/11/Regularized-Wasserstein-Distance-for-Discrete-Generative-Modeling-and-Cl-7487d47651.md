---
title: "Regularized Wasserstein Distance for Discrete Generative Modeling and Clustering Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00653"
tags: ["离散生成聚类", "Wasserstein距离", "DDN"]
---

# Regularized Wasserstein Distance for Discrete Generative Modeling and Clustering Analysis

论文将聚类建模为离散生成建模，用正则化Wasserstein距离稳定离散分布网络训练，推理成本随聚类数对数增长。

[阅读原文](https://arxiv.org/abs/2611.00653)

## 内容

arXiv:2611.00653v1 Announce Type: new
Abstract: In this paper, we formulate clustering analysis as discrete generative modeling. Specifically, when the generator is restricted to a finite candidate space, the generated samples naturally emerge as the most representative prototypes of the underlying data distribution. To model such a discrete candidate space, we employ a Discrete Distribution Network (DDN). However, DDN suffers from unstable training due to its hard nearest-neighbor selection. To stabilize training and encourage geometric consistency, we replace DDN's l2 loss between images with regularized Wasserstein distance between the empirical distributions of real and generated images. The resulting framework, termed Discrete Generative Clustering (DGC), offers four notable advantages: 1) the learned cluster centers are directly interpretable, as they are realistic synthetic samples; 2) the inference cost scales logarithmically with the number of clusters, i.e., O(log K), making the method scalable to extremely large K; 3) the regularized Wasserstein distance provides a smooth and well-behaved optimization objective that facilitates stable convergence, whereas DDN's l2 loss tends to converge to poor local optima; and 4) DGC replaces DDN's nearest-neighbor selection with random-neighbor selection, which avoids the density shift problem during multi-step forward. Extensive experiments on several benchmarks demonstrate the effectiveness and desirable properties of DGC. The code is publicly available at GitHub.
