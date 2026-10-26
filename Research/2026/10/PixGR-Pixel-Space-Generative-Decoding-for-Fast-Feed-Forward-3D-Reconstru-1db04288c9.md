---
title: "PixGR: Pixel-Space Generative Decoding for Fast Feed-Forward 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31908"
tags: ["PixGR", "3D高斯重建", "像素空间流匹配"]
---

# PixGR: Pixel-Space Generative Decoding for Fast Feed-Forward 3D Reconstruction

PixGR把像素空间生成建模引入前馈3D高斯重建，稀疏视角优于回归方法且保持亚秒推理。

[阅读原文](https://arxiv.org/abs/2610.31908)

## 内容

arXiv:2610.31908v1 Announce Type: new
Abstract: We present PixGR, an efficient framework that integrates lightweight pixel-space generative modeling into feed-forward 3D Gaussian reconstruction to model scene uncertainty. Context observations are encoded once into a scene latent representation, which conditions generative decoding from noisy target views to produce a shared 3D Gaussian representation. We formulate this process using pixel-space flow matching, enabling end-to-end optimization of 3D reconstruction with direct pixel-space generative supervision through differentiable rendering. This avoids VAE-based latent compression and error propagation inherent in previous two-stage pipelines. To preserve feed-forward efficiency, PixGR caches the scene representation and performs iterative inference using a lightweight DiT decoder. Experiments demonstrate that PixGR outperforms regression-based approaches in challenging sparse-view settings, particularly with widely spaced observations and view extrapolation. Meanwhile, it maintains sub-second inference and remains competitive with substantially heavier pretrained generative models. Our project page is available at https://ranrhuang.github.io/pixgr/.
