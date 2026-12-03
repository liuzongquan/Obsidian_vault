---
title: "Cross-Phase-Stable Prefix Anchoring with Compensatory Suffix Diffusion for Time-Conditioned DCE-MRI Synthesis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03773"
tags: ["DCE-MRI", "前缀锚定", "扩散合成"]
---

# Cross-Phase-Stable Prefix Anchoring with Compensatory Suffix Diffusion for Time-Conditioned DCE-MRI Synthesis

提出前缀锚定的时间条件扩散框架，固定增强前潜在前缀仅生成补偿后缀，完成DCE-MRI多期图像合成。

[阅读原文](https://arxiv.org/abs/2612.03773)

## 内容

arXiv:2612.03773v1 Announce Type: new
Abstract: Multi-phase dynamic contrast-enhanced magnetic resonance imaging (DCE-MRI) repeatedly observes the same patient before and after contrast-agent administration, resulting in comparatively stable patient-specific information alongside time-varying enhancement. Existing full-target, dense-residual, and learned-factorization approaches account for this asymmetry in different ways, but do not empirically determine which source-derived components can be inherited unchanged and which must be generated for a queried post-contrast phase. We investigate this representation-allocation problem within the residual multi-scale hierarchy of a vector-quantized variational autoencoder (VQ-VAE). Cross-cohort analysis reveals a reproducible coarse-to-fine stability gradient, with early-scale representations providing comparatively stable candidates for a reusable pre-contrast anchor. A controlled oracle analysis further shows that, after fixing this prefix, re-quantizing the remaining target residual constructs an alternative, anchor-compatible suffix that recovers the post-contrast appearance with negligible reconstruction loss. Component-wise decoder sensitivity additionally indicates that the compensatory suffix responds more locally around contrast-enhancing regions. Based on these findings, we propose a prefix-anchored, time-conditioned diffusion framework that directly inherits and fixes the pre-contrast prefix, predicts only the compensatory suffix from the pre-contrast image and elapsed acquisition time, and reconstructs the target by adding the two components and decoding them with the frozen VQ-VAE. Experiments on multi-phase DCE-MRI synthesis demonstrate the effectiveness of the proposed representation-allocation strategy against representative baselines spanning full-target diffusion, image translation, and temporal-dynamics modeling.
