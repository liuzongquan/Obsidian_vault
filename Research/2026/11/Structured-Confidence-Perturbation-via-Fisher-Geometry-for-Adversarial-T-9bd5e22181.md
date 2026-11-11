---
title: "Structured Confidence Perturbation via Fisher Geometry for Adversarial Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14046"
tags: ["Fisher几何", "对抗训练", "置信结构"]
---

# Structured Confidence Perturbation via Fisher Geometry for Adversarial Training

提出基于Fisher几何的置信结构扰动对抗训练，提升高置信区域结构扰动的鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.14046)

## 内容

arXiv:2611.14046v1 Announce Type: cross
Abstract: Adversarial training is often plagued by "pseudo-attacks", perturbations that significantly increase the loss value but fail to truly alter the model's confidence structure. To address this, we propose two complementary approaches to directly attack and defend against confidence structure deformation. First, building upon the traditional loss maximization perspective, we introduce a hybrid objective that integrates cross-entropy and KL divergence, encouraging adversarial examples to simultaneously disrupt prediction accuracy and distribution consistency. Second, we geometrically reconstruct adversarial training by generating perturbations that maximize the distribution distance on the confidence manifold. Theoretical analysis shows that the optimal perturbation direction aligns with the principal eigenvectors of the Fisher information matrix. We also propose an efficient algorithm to avoid high-dimensional matrix computations. Experiments on multiple datasets and model architectures demonstrate that our method outperforms existing methods in adversarial robustness and robust transferability, particularly excelling in structural perturbations within high-confidence regions.
