---
title: "Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00983"
tags: ["XSR", "扩散模型", "超分辨率"]
---

# Let Diffusion Turn to Fidelity: A One-Step x-Prediction Diffusion Model for Faithful Real-World Image Super-Resolution

提出一步x-prediction扩散模型XSR，通过三阶段训练实现真实世界图像超分，在保真度与感知质量上达SOTA且单步推理。

[阅读原文](https://arxiv.org/abs/2612.00983)

## 内容

arXiv:2612.00983v1 Announce Type: new
Abstract: Diffusion models substantially improve perceptual quality in real-world image super-resolution through rich generative priors. However, existing methods still struggle to preserve fidelity to the low-resolution input, often leading to inconsistencies in reconstructed textures. Recently, JiT has demonstrated that x-prediction, which directly predicts clean features, enables more accurate denoising than velocity prediction, offering a new perspective for improving reconstruction fidelity. Motivated by this insight, we propose XSR, a one-step x-prediction diffusion model for faithful image super-resolution. Specifically, we introduce a training-friendly three-stage training pipeline: (i) training a multi-step super-resolution model by integrating low-resolution guidance into the attention mechanism of a pre-trained DiT-based diffusion model; (ii) developing an x-Predict transformation block alongside LoRA adapters in the model, enabling it to directly predict clean features from noisy ones; and (iii) distilling the multi-step super-resolution model into a one-step super-resolution model. As a result, XSR achieves state-of-the-art performance in both reconstruction fidelity and perceptual quality across multiple benchmark datasets while enabling efficient inference with only a single diffusion step.
