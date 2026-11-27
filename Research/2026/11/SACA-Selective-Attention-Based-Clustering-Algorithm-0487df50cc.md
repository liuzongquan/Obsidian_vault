---
title: "SACA: Selective Attention-Based Clustering Algorithm"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2508.17150"
tags: ["SACA", "密度聚类", "自适应阈值"]
---

# SACA: Selective Attention-Based Clustering Algorithm

提出受选择性注意启发的密度聚类算法SACA，通过自适应阈值过滤稀疏点并重建簇结构，减少参数调优依赖。

[阅读原文](https://arxiv.org/abs/2508.17150)

## 内容

arXiv:2508.17150v3 Announce Type: replace-cross
Abstract: Clustering algorithms are fundamental tools across many fields, with density-based methods offering particular advantages in identifying arbitrarily shaped clusters and handling noise. However, their effectiveness is often limited by the requirement of critical parameter tuning by users, which typically requires significant domain expertise. This paper introduces a novel density-based clustering algorithm loosely inspired by the concept of selective attention, designed to minimize reliance on parameter tuning for most applications. The proposed method computes an adaptive threshold to exclude sparsely distributed points and outliers, constructs an initial cluster framework, and subsequently reintegrates the filtered points to refine the final results. Extensive experiments on diverse benchmark datasets demonstrate the robustness, accuracy, and ease of use of the proposed approach, establishing it as a powerful alternative to conventional density-based clustering techniques.
