---
title: "Multi-scale Multiple Scattering Neural Operator for Inverse Medium Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39460"
tags: ["MSNO", "逆散射", "神经算子"]
---

# Multi-scale Multiple Scattering Neural Operator for Inverse Medium Problems

提出多尺度多次散射神经算子MSNO，将Born迭代结构融入可学习前向模型，用于波场预测与介质重建。

[阅读原文](https://arxiv.org/abs/2611.39460)

## 内容

arXiv:2611.39460v1 Announce Type: new
Abstract: Accurate wavefield prediction and fine-scale medium reconstruction remain challenging for neural operators, in the presence of multiple scattering and rapidly oscillating wavefields. We propose a latent-space Multiple Scattering Neural Operator (MSNO) that incorporates the recursive structure of the Born iteration for the Helmholtz equation into a learnable forward model. MSNO approximates the mapping from the medium contrast and incident field to the total wavefield through spectral interactions and recursive latent updates with shared parameters. An auxiliary autoencoder loss encourages encoder--decoder reconstruction consistency for the incident field. We develop a multiscale extension, MS-MSNO, that combines scale-conditioned branches with spectrally adaptive fusion. The fusion weights are computed for each input from the radial spectral responses of the branch predictions, enabling sample-dependent aggregation. The differentiable forward surrogate supports gradient-based medium reconstruction without separate forward and adjoint PDE solves during inversion. Experiments on synthetic electromagnetic and acoustic breast-phantom datasets show improved forward prediction and inverse reconstruction relative to the FNO and BFNO baselines. Spectral analyses and ablation studies support improved approximation of upper-frequency wavefield components and recovery of fine-scale structures. In the breast-phantom experiment, MS-MSNO achieves these accuracy gains with a parameter count and training time per epoch comparable to those of single-scale FNO.
