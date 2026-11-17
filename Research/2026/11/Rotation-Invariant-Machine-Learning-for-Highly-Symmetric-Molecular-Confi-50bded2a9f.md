---
title: "Rotation-Invariant Machine Learning for Highly Symmetric Molecular Configurations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21308"
tags: ["HIP-HOP", "旋转不变表征", "分子机器学习"]
---

# Rotation-Invariant Machine Learning for Highly Symmetric Molecular Configurations

提出对称构型基准并扩展HIP-HOP不变基，甲烷数据上误差最低，精度接近EquiformerV3且推理快3.2倍。

[阅读原文](https://arxiv.org/abs/2611.21308)

## 内容

arXiv:2611.21308v1 Announce Type: cross
Abstract: Atomistic machine learning can approximate expensive quantum mechanical calculations at a fraction of their computational cost, but accuracy depends strongly on how the three-dimensional atomic environments are represented. Invariant representations enable fast computation but can fail to distinguish geometrically distinct configurations, especially in highly symmetric environments. We introduce a lightweight benchmark to evaluate expressivity on $n$-fold symmetric configurations, and use it to expose degeneracies in both invariant and equivariant architectures. Guided by these results, we construct a new invariant basis for HIP-HOP which resolves most of the identified failures. On a methane simulation dataset, the extended basis achieves the lowest error among the HIP-HOP variants and has similar accuracy to EquiformerV3 while running $3.2\times$ faster at inference. These results show that carefully constructed invariant representations can mitigate key expressivity limitations while balancing accuracy and computational efficiency.
