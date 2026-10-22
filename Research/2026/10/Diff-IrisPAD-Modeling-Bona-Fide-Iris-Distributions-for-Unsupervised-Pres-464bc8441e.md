---
title: "Diff-IrisPAD: Modeling Bona Fide Iris Distributions for Unsupervised Presentation Attack Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29611"
tags: ["Diff-IrisPAD", "虹膜活体检测", "扩散模型"]
---

# Diff-IrisPAD: Modeling Bona Fide Iris Distributions for Unsupervised Presentation Attack Detection

提出无监督虹膜呈现攻击检测框架Diff-IrisPAD，基于布朗桥扩散建模真实虹膜分布，整体ACER为30.52。

[阅读原文](https://arxiv.org/abs/2610.29611)

## 内容

arXiv:2610.29611v1 Announce Type: new
Abstract: Iris recognition systems are vulnerable to presentation attacks (PAs), including textured contact lenses, print replays, and synthetic irises. Existing PAD methods rely on supervised learning with attack data, limiting generalization to unseen attacks and new sensors. We propose Diff-IrisPAD, an unsupervised framework based on Brownian Bridge Diffusion that models bona fide iris distributions without using attack samples. The method reconstructs clean iris textures from degraded inputs and detects attacks via reconstruction inconsistency using ViT scoring and pixel-level measures. Experiments on a large-scale multi-sensor dataset (125K+ images, NIR and VIS, 8 attack types) show that Diff-IrisPAD achieves an overall ACER of 30.52, significantly outperforming diffusion-based baselines while demonstrating strong generalization to unseen attacks. These results highlight the effectiveness of diffusion-based bona fide modeling for robust and scalable iris PAD.
