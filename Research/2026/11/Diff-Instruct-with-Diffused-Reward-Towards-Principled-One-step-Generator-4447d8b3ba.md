---
title: "Diff-Instruct with Diffused Reward: Towards Principled One-step Generator RL"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.24001"
tags: ["DIDR", "单步生成", "扩散奖励"]
---

# Diff-Instruct with Diffused Reward: Towards Principled One-step Generator RL

提出DIDR轨迹级对齐框架，将奖励扩散到各噪声级，单步生成在偏好对齐上超越50步教师。

[阅读原文](https://arxiv.org/abs/2605.24001)

## 内容

arXiv:2605.24001v3 Announce Type: replace-cross
Abstract: Recent advances in one-step text-to-image generation have enabled real-time synthesis with remarkable efficiency and quality. Previous reinforcement learning methods for one-step generators combine image-space reward optimization with diffusion noisy-space distribution matching. This paradigm brings challenges due to a mismatch between terminal reward optimization and the underlying generative dynamics. As a result, optimization tends to exploit stochastic degrees of freedom, often improving reward at the expense of image fidelity. To address this issue, we propose Diff-Instruct with Diffused Reward (DIDR), a data-free trajectory-level alignment framework derived from Integral KL minimization. DIDR propagates the RLHF-optimal reward-tilted clean-image distribution across all noise levels along the diffusion trajectory. We show that this objective admits the same minimizer as clean-image RLHF, while naturally inducing the Diffused Reward Score (DRS), which acts as a reward-driven correction to the reference score function. To make this practical, we further introduce the Diffused Reward Proxy (DRP), an efficient estimator of DRS based on differentiable short-step denoising. Extensive experiments demonstrate that DIDR consistently Pareto-dominates existing one-step SDXL baselines. Moreover, when transferred to a 6B DiT backbone (Z-Image), DIDR surpasses its 50-step teacher in preference alignment while requiring only a single generation step. Code: https://github.com/Junyi-W/DIDR
