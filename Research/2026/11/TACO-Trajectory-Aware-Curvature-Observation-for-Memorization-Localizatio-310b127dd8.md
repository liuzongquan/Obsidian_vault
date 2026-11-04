---
title: "TACO: Trajectory-Aware Curvature Observation for Memorization Localization and Mitigation in Diffusion Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41520"
tags: ["TACO", "扩散模型", "记忆定位"]
---

# TACO: Trajectory-Aware Curvature Observation for Memorization Localization and Mitigation in Diffusion Models

论文提出轨迹感知曲率观察 TACO，用于定位并定向抑制扩散模型对训练图像的局部记忆。

[阅读原文](https://arxiv.org/abs/2610.41520)

## 内容

arXiv:2610.41520v2 Announce Type: replace
Abstract: Text-to-image diffusion models can reproduce memorized training content within localized image regions, making precise localization essential for targeted mitigation. However, curvature observations at a single denoising state can contain transient responses, while spatially uniform mitigation may disrupt prompt-relevant content. We present Trajectory-Aware Curvature Observation (TACO), a unified framework for local memorization detection and mitigation in diffusion models. Our empirical analysis reveals that memorization-related curvature becomes pronounced during late-stage denoising and persists at consistent spatial locations across neighboring states. Motivated by these observations, TACO aggregates prompt-dependent curvature responses along the late denoising trajectory and applies latent-guided spatial refinement to improve spatial coherence. The resulting memorization map serves both as a localization signal and as a spatial control signal for mitigation. Specifically, TACO uses this map to steer existing inference-time interventions toward memorization-related regions through spatial reweighting and localized guidance correction. Extensive experiments demonstrate that TACO consistently outperforms competing localization methods and improves the Pareto trade-off between memorization suppression and generation quality. These results establish trajectory-aware spatial analysis as an effective link between memorization localization and targeted mitigation.
