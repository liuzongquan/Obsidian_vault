---
title: "An Efficient Training Paradigm for Image Restoration via Improved Fr\\'echet Loss"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20805"
tags: ["FDIR", "图像复原", "Fréchet距离"]
---

# An Efficient Training Paradigm for Image Restoration via Improved Fr\'echet Loss

用可计算的Fréchet特征分布损失做单步图像复原训练，仅优化LoRA参数即获强感知质量。

[阅读原文](https://arxiv.org/abs/2611.20805)

## 内容

arXiv:2611.20805v1 Announce Type: new
Abstract: Diffusion-based image restoration achieves strong perceptual quality but typically relies on iterative sampling, leading to slow inference. Existing single-step methods often use diffusion distillation or adversarial training, complicating optimization. To simplify training, we propose FDIR, a framework for training single-pass generative restoration models through regression-style supervised optimization using directly computable objectives. To realize this paradigm, FDIR employs the Fr\'echet distance to match the feature distributions of restored and real images in frozen representation spaces, providing explicit distribution-level supervision. To better accommodate image restoration, we incorporate local patch features to capture fine-grained restoration discrepancies. Moreover, we introduce instance-adaptive statistics by combining the feature moments of each SR-HQ pair with synchronized historical statistics, allowing distribution matching to incorporate input-specific correspondence while retaining distribution-level context. FDIR optimizes only the LoRA parameters of the restoration backbone. Experiments demonstrate strong perceptual restoration quality and efficient training, suggesting a simpler paradigm for generative image restoration.
