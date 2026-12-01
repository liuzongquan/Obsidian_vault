---
title: "ODF-Net: Orientation Diffusion for Corruption-Robust Recognition on Degraded Media"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37998"
tags: ["ODF-Net", "方向滤波器", "损坏鲁棒性"]
---

# ODF-Net: Orientation Diffusion for Corruption-Robust Recognition on Degraded Media

提出ODF-Net，用固定方向滤波器组与扩散编码器替代ResNet深层，仅用干净数据训练即提升损坏鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.37998)

## 内容

arXiv:2611.37998v1 Announce Type: new
Abstract: Convolutional networks lean on local texture statistics, which leaves them fragile the moment appearance shifts, even when the objects themselves are untouched. In multimedia systems that fragility is routine rather than hypothetical: images and video frames reach a classifier only after lossy compression, transcoding, rescaling, and sensor noise, and every one of those steps perturbs appearance while leaving structure intact. The usual remedies, corruption-aware augmentation and adversarial training, need access to corrupted data and add real training cost. We take an architectural route instead. ODF-Net pairs a truncated ResNet trunk with a structural pathway built from a fixed orientation filter bank and a learnable diffusion encoder, and combines the two only at the deepest stage, where that pathway and a small fusion head stand in for the residual stage we remove. Every model is trained on clean data alone. On CIFAR-10-C and CIFAR-100-C, ODF-Net improves corruption robustness across all four backbone and dataset pairs while using 63% and 57% fewer parameters than the full-depth ResNet-18 and ResNet-50 baselines. ODF-Net-18 reaches 75.97% mean Corruption Accuracy on CIFAR-10-C, 5.81 points above its baseline. Pixelation gains 9.52 and 10.53 points across the two backbones and is the most improved corruption on CIFAR-100-C; JPEG compression gains 2.31 and 2.93 points. Better robustness at a smaller parameter budget, without ever showing the model a corrupted image, is an attractive operating point for recognition on degraded media.
