---
title: "Fine-Grained Caching for Diffusion Transformers with Few Calibration Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2512.05134"
tags: ["DiT缓存", "条件共模抑制", "1.7倍加速"]
---

# Fine-Grained Caching for Diffusion Transformers with Few Calibration Conditions

提出免训练模块复用调度，依据条件共模抑制效应构建Cache Book，图像模型加速1.66-1.72倍、视频1.54-1.68倍。

[阅读原文](https://arxiv.org/abs/2512.05134)

## 内容

arXiv:2512.05134v3 Announce Type: replace
Abstract: Diffusion transformers require repeated denoiser evaluations, making image and video generation computationally expensive. We propose a training-free framework that uses a few calibration conditions to construct a fixed, fine-grained module-reuse schedule without schedule search. The design is motivated by an empirical effect along deterministic sampling trajectories: with initial noise fixed, condition-dependent deviations in several module outputs evolve similarly across adjacent steps, so temporal differencing attenuates much of their variation. We term this effect Conditional Common-Mode Rejection (CCMR). Motivated by this observation, we rank timestep--layer--module locations using normalized ratios of consecutive feature displacements and construct a Cache Book through two-stage calibration. The second stage updates a scorer-only reference with each provisional bit after recording its indexed score, while retaining full-compute trajectories. At inference, the fixed schedule requires no per-input policy estimation and can be nested within fixed step-wise cache policies. Module caching alone achieves $1.66$--$1.72\times$ speedup on the evaluated image models and $1.54$--$1.68\times$ on the video models. Combining it with MagCache or SeaCache provides further acceleration at a model-dependent cost in paired fidelity.
