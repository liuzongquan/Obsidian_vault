---
title: "Complexity-guided Regularization for Generalizable Human Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35152"
tags: ["人体高斯", "复杂度先验", "CGR-GS"]
---

# Complexity-guided Regularization for Generalizable Human Gaussian Splatting

用局部熵复杂度先验约束高斯密度，改善可泛化人体高斯泼溅的细节重建。

[阅读原文](https://arxiv.org/abs/2610.35152)

## 内容

arXiv:2610.35152v1 Announce Type: new
Abstract: Recent studies on generalizable human Gaussian splatting have achieved the notable progress in synthesizing novel views of unseen human subjects from multi-view images. Despite this progress, existing methods still struggle to represent fine-grained details of human subjects, which inherently involve high geometric and textural complexity. This is because previous methods do not impose a constraint on how densely Gaussians are placed, which often leads to blurry rendering results in complex regions. To address this problem, we propose a complexity-guided regularization scheme. The key idea is to leverage a complexity prior computed via the local entropy in geometric and textural characteristics of a clothed human. This effectively prevents Gaussians from being coarsely placed in complex regions, which facilitates the faithful reconstruction of intricate structures. Furthermore, we sample local patches predominantly from complex regions according to this complexity prior, which allows the model to be sufficiently supervised by local details. Experimental results on benchmark datasets demonstrate that our method delivers state-of-the-art performance while maintaining the real-time inference speed in generalizable human Gaussian splatting. The code and model are publicly available at https://github.com/DCVL-3D/CGR-GS\_release.
