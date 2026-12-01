---
title: "FastLayered: Training-Free Acceleration for Image-to-Layer Generation via Composite-Guided Velocity Calibration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39707"
tags: ["FastLayered", "图像分层", "免训练加速"]
---

# FastLayered: Training-Free Acceleration for Image-to-Layer Generation via Composite-Guided Velocity Calibration

提出FastLayered用复合引导速度校准加速图像到图层生成，在Qwen-Image-Layered上实现5.44倍推理加速。

[阅读原文](https://arxiv.org/abs/2611.39707)

## 内容

arXiv:2611.39707v1 Announce Type: new
Abstract: Recent advances in image-to-layer (I2L) generation enable editable image decomposition by jointly denoising multiple RGBA layers. However, the inference cost increases significantly with the number of output layers. Existing training-free velocity forecasting methods use historical velocities to accelerate Flow Matching inference. Surprisingly, when applied directly to I2L, they perform worse than simple velocity reuse. We further find that consecutive velocity increments in I2L are predominantly negatively correlated in direction. This makes velocity prediction difficult when simply extending historical trends. To address this challenge, we propose \textbf{FastLayered}, a training-free acceleration method based on Composite-Guided Velocity Calibration (CGVC). Specifically, we use the input-image latent as an approximate endpoint reference to predict the composite velocity. For each output layer, we combine velocities from the two most recent full model evaluations to predict its velocity direction. We then use the relative magnitude change of the composite velocity to predict its velocity magnitude. Experiments on Crello and Figma show that FastLayered achieves a \textbf{5.44$\times$} inference speedup on Qwen-Image-Layered while maintaining competitive generation quality. Under identical sampling schedules, FastLayered outperforms the compared velocity forecasting methods in both layer decomposition accuracy and global reconstruction fidelity. It reduces LPIPS by \textbf{up to 14.68\%} and improves PSNR by \textbf{up to 1.95 dB}.
