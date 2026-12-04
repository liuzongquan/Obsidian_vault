---
title: "MetaCluster: Enabling Deep Compression of Kolmogorov-Arnold Networks"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.19105"
tags: ["MetaCluster", "KAN压缩", "码本聚类"]
---

# MetaCluster: Enabling Deep Compression of Kolmogorov-Arnold Networks

MetaCluster用元学习约束KAN系数向量并聚类共享质心，参数存储最多压缩80倍且精度损失极小。

[阅读原文](https://arxiv.org/abs/2510.19105)

## 内容

arXiv:2510.19105v3 Announce Type: replace-cross
Abstract: Kolmogorov-Arnold Networks (KANs) replace scalar weights with per-edge vectors of basis coefficients, thereby increasing expressivity and accuracy while also leading to a multiplicative increase in parameters and memory usage. We propose MetaCluster, a framework that makes KANs highly compressible without sacrificing accuracy. Specifically, a lightweight meta-learner, trained jointly with the KAN, maps low-dimensional embeddings to coefficient vectors, thereby constraining them to lie on a low-dimensional manifold amenable to clustering. We then run K-means in coefficient space and replace per-edge vectors with shared centroids. Afterward, the meta-learner can be discarded, and a brief fine-tuning of the centroid codebook recovers any residual accuracy loss. The resulting model stores only a small codebook and per-edge indices, exploiting the vector nature of KAN parameters to amortize storage across multiple coefficients. On MNIST, CIFAR-10, and CIFAR-100, across standard KANs and ConvKANs using multiple basis functions, MetaCluster achieves a reduction of up to $80\times$ in parameter storage, with minimal impact on accuracy. Similarly, in high-dimensional equation modeling tasks, MetaCluster achieves a $124.1\times$ parameter reduction while preserving baseline MSE.
