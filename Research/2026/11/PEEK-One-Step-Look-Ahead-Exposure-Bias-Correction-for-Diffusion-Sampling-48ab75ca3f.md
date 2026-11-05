---
title: "PEEK: One-Step-Look-Ahead Exposure Bias Correction for Diffusion Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05407"
tags: ["PEEK", "扩散采样", "曝光偏差"]
---

# PEEK: One-Step-Look-Ahead Exposure Bias Correction for Diffusion Sampling

提出PEEK，无需训练的确定性采样插件，用一步前瞻与插值缓解曝光偏差，FID最多改善49.3%。

[阅读原文](https://arxiv.org/abs/2611.05407)

## 内容

arXiv:2611.05407v1 Announce Type: cross
Abstract: Diffusion image generators are successful due to accurate denoising networks and strong numerical samplers. Yet the two components are not fully matched. During sampling, the denoiser predicts for the next step based on flawed input that differ much from the real data. This train-test gap, or exposure bias, caps image generation quality (i.e., blurry, lacking in details or awkward in shape). To mitigate the problem, we propose PEEK, a novel training-free deterministic sampler plugin. At each eligible denoising step, PEEK first performs a provisional one-step update, evaluates the denoiser once at the look-ahead state, and interpolates it with the one-step-later prediction to form the next noisy state. By taking the additional step, we obtain a generally more-image-like prediction from the higher-signal noisy state, mitigating the exposure bias. To optimize the interpolation positions, PEEK searches for an interpolation schedule search made efficient by the prefix and baseline noise-schedule-rebasing caches. On 8 pixel-space and latent-space diffusion models with unconditional, label-guided, and text-guided settings across various output resolutions, PEEK consistently improves over NFE-matched baselines, with FID improvements up to 49.3\% at minimal extra computation cost (e.g., the one-time-per-model calibration takes at most 2.2 minutes across our experiments.). Project website is at https://dachengruoque.github.io/PEEK-Video/.
