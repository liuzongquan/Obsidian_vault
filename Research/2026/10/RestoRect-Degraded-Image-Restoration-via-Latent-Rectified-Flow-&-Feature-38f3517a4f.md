---
title: "RestoRect: Degraded Image Restoration via Latent Rectified Flow & Feature Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.23480"
tags: ["RestoRect", "图像修复", "流匹配蒸馏"]
---

# RestoRect: Degraded Image Restoration via Latent Rectified Flow & Feature Distillation

RestoRect用潜在整流流重构造特征蒸馏，在15个修复数据集上训练更稳、推理更快。

[阅读原文](https://arxiv.org/abs/2509.23480)

## 内容

arXiv:2509.23480v3 Announce Type: replace
Abstract: Current approaches for restoration of degraded images face a trade-off: high-performance models are slow for practical use, while fast models produce poor results. Knowledge distillation transfers teacher knowledge to students, but existing static feature matching methods cannot capture how modern transformer architectures dynamically generate features. We propose a novel Latent Rectified Flow Feature Distillation method for restoring degraded images called \textbf{'RestoRect'}. We apply rectified flow to reformulate feature distillation as a generative process where students learn to synthesize teacher-quality features through learnable trajectories in latent space. Our framework combines Retinex decomposition with learnable anisotropic diffusion constraints, and trigonometric color space polarization. We introduce a Feature Layer Extraction loss for robust knowledge transfer between different network architectures through cross-normalized transformer feature alignment with percentile-based outlier detection. RestoRect achieves better training stability, and faster convergence and inference while preserving restoration quality, demonstrating superior results across 15 image restoration datasets, covering 4 tasks, on 10 metrics against baselines.
