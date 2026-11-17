---
title: "Accelerating Variational Cone-Beam CT Reconstruction with Learned Warm Starts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18801"
tags: ["CBCT重建", "热启动", "变分重建"]
---

# Accelerating Variational Cone-Beam CT Reconstruction with Learned Warm Starts

用图像域网络精炼FDK结果作为变分重建初值，保持原前向模型与正则不变，盆腔CT上重建时间缩短三倍以上。

[阅读原文](https://arxiv.org/abs/2611.18801)

## 内容

arXiv:2611.18801v1 Announce Type: cross
Abstract: Variational reconstruction provides a rigorous framework for cone-beam computed tomography (CBCT) by combining an explicit acquisition model with image priors. However, iterative optimization remains computationally demanding, particularly under severe noise and sparse-view conditions. Although learning-based methods achieve high reconstruction quality, they often replace the original variational formulation with learned optimization schemes or nonlinear equilibrium models. We propose a neural network-guided warm-start framework that accelerates variational reconstruction while preserving its original formulation. Projection data are first reconstructed using the Feldkamp-Davis-Kress (FDK) algorithm, and the resulting image is refined by an image-domain neural network. The network output is used solely to initialize the subsequent model-based optimization, leaving the forward model, data-fidelity term, regularization, and optimization scheme unchanged. A pre-regularization step further improves compatibility with the variational priors. Experiments on pelvic CT images from the SynthRAD2025 challenge show a more than threefold reduction in reconstruction time while maintaining comparable image quality.
