---
title: "OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40957"
tags: ["图像复原", "分数蒸馏", "OTTER"]
---

# OTTER: One-Step Teacher-Free Image Restoration via Nonparametric Score Distillation

提出无需教师模型的非参数分数蒸馏OTTER，用于一步扩散图像复原。

[阅读原文](https://arxiv.org/abs/2611.40957)

## 内容

arXiv:2611.40957v2 Announce Type: replace
Abstract: Conventional score distillation provides distribution-level supervision for one-step diffusion restoration but typically requires a Teacher Model and an Auxiliary Network. Drifting removes the Auxiliary Network by estimating supervision directly from sample sets. However, deterministic paired restoration provides only one high-quality target and one student output per input, a limitation we term conditional sample collapse. We address this limitation through OTTER, which introduces Nonparametric Score Distillation as a teacher-free, task- and backbone-agnostic training objective for paired image restoration. Our central insight is that spatial recurrence within a single image pair supplies internal surrogate samples for attraction and repulsion. We construct these sample sets from recurring high-quality residuals and corresponding student residuals relative to the low-quality input. Attraction weights computed solely from high-quality residuals reduce sensitivity to student errors. Regression toward the drifted target operates on the high-frequency band of decoded images, while paired reconstruction losses preserve fidelity. In the diffusion setting, OTTER trains with a single diffusion-scale network forward pass per iteration, without a Teacher Model, Auxiliary Network, Discriminator, or alternating optimization. Experiments on real-world image super-resolution and all-in-one image restoration demonstrate improved fidelity and perceptual similarity with U-Net, diffusion transformer, and Restormer backbones.
