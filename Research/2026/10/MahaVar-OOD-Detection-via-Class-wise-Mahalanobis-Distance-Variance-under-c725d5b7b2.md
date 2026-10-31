---
title: "MahaVar: OOD Detection via Class-wise Mahalanobis Distance Variance under Neural Collapse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.14413"
tags: ["MahaVar", "OOD检测", "神经坍缩"]
---

# MahaVar: OOD Detection via Class-wise Mahalanobis Distance Variance under Neural Collapse

基于神经坍缩解释ID样本类间马氏距离高方差，加入方差项后在CIFAR-100与ImageNet取得SOTA。

[阅读原文](https://arxiv.org/abs/2605.14413)

## 内容

arXiv:2605.14413v2 Announce Type: replace-cross
Abstract: Out-of-distribution (OOD) detection is a critical component for ensuring the reliability of deep neural networks in safety-critical applications. In this work, we present a key empirical observation: for in-distribution (ID) samples, class-wise Mahalanobis distances exhibit a pronounced sharp minimum structure, where the distance to the nearest class is small while distances to all other classes remain large, resulting in high variance across classes. In contrast, OOD samples tend to exhibit a less pronounced sharp minimum structure, producing comparatively lower variance across classes. We further provide a theoretical analysis grounding this observation in Neural Collapse geometry: under relaxed Neural Collapse assumptions on within-class compactness and inter-class separation, ID samples are shown to structurally exhibit high class-wise distance variance, offering a theoretical basis for its use as an OOD score. Motivated by this observation and its theoretical backing, we propose MahaVar, a simple and effective post-hoc OOD detector that augments the Mahalanobis distance with a class-wise distance variance term. Following the OpenOOD v1.5 benchmark protocol, MahaVar achieves state-of-the-art performance on CIFAR-100 and ImageNet, with consistent improvements in both AUROC and FPR@95 over existing Mahalanobis-based methods across all benchmarks.
