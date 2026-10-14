---
title: "Measuring Learned Equivariance: An Information Theoretic Approach"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17269"
tags: ["学习等变性", "信息论", "CKA"]
---

# Measuring Learned Equivariance: An Information Theoretic Approach

提出用归一化互信息和CKA测量神经网络学习到的等变性，无需恢复隐藏变换规则。

[阅读原文](https://arxiv.org/abs/2610.17269)

## 内容

arXiv:2610.17269v1 Announce Type: cross
Abstract: Learning symmetries through data augmentation offers an alternative to architectural equivariance, but does not guarantee that a network respects those symmetries. Measuring learned equivariance is especially difficult for intermediate representations, whose group actions are not specified. In a finite discrete setting, we show that equivariance requires representations of original and transformed inputs to determine one another exactly, yielding a test based on normalized mutual information (NMI). For high-dimensional activations, we use centered kernel alignment (CKA) as a scalable test, with an exact guarantee for orthogonal feature transformations. Across architectures and tasks, augmentation usually increases transformation consistency, showing that learned equivariance can be probed directly from representations without recovering the hidden transformation rules that relate them.
