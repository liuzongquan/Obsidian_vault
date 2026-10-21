---
title: "KoalaGS: Complexity-Aware Continuous Level of Detail for Gaussian Splatting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28615"
tags: ["KoalaGS", "高斯泼溅", "细节层次"]
---

# KoalaGS: Complexity-Aware Continuous Level of Detail for Gaussian Splatting

KoalaGS用图像复杂度先验分配高斯容量，实现高斯泼溅连续细节层次。

[阅读原文](https://arxiv.org/abs/2610.28615)

## 内容

arXiv:2610.28615v1 Announce Type: new
Abstract: Deploying a trained 3D Gaussian Splatting scene under shrinking compute budgets requires one primitive set to remain effective when rendered at smaller prefixes. In this continuous level of detail (LoD) setting, the challenge is to decide which Gaussians should retain capacity as the budget decreases. A pilot study on 3DGS-MCMC reconstructions shows that image complexity, computed from the input views before optimization, predicts where reconstruction error concentrates in image and 3D space. It also reveals that simple regions contain too many Gaussians and degrade as much as complex ones at lower budgets, despite being inherently cheaper to represent. Subsequently, in KoalaGS, during training we use this complexity prior to bias relocation toward poorly reconstructed areas while ensuring smooth degradation across LoDs. A primitive importance score then enables inference at low-capacity, while preserving the scene structure. Tested across three datasets, KoalaGS maintains competitive full-capacity quality while significantly improving quality across the budget spectrum, yielding smoother transitions across LoDs, and enabling faster progressive streaming.
