---
title: "Diffusion Plug-in Priors for Self-Supervised Ultrasound Video Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05206"
tags: ["UltraDiff", "超声视频"]
---

# Diffusion Plug-in Priors for Self-Supervised Ultrasound Video Restoration

提出UltraDiff以冻结扩散模型为插件先验，无需配对数据实现超声视频超分去噪，PSNR提升1.24dB。

[阅读原文](https://arxiv.org/abs/2611.05206)

## 内容

arXiv:2611.05206v2 Announce Type: replace
Abstract: Ultrasound videos are limited by hardware-constrained spatial resolution and signal-dependent speckle, while paired low- and high-resolution acquisitions for supervised restoration are rarely available. We aim to jointly super-resolve and despeckle ultrasound videos without paired training data or network retraining. We propose UltraDiff, which uses a frozen pre-trained diffusion model (DM) as a plug-in prior and restores each frame by optimizing the latent seed of the DM sampler under a range-constrained maximum a posteriori formulation. We derive a speckle-aware data-fidelity term from a Rayleigh scale-family model and characterize its relative-residual and variance-adaptive weighting properties. We further introduce a stabilized fidelity that is bounded below and strictly convex in log intensity for positive observations in its unclamped form. A total-variation regularizer complements the DM prior, and a temporal seed update warm-starts each frame from the optimized seed of its predecessor. On EchoNet-LVH videos with simulated speckle and additive noise, UltraDiff with a natural-image prior improves PSNR by 1.24\,dB over the strongest baseline, and ultrasound-related priors improve it further. On real clinical echocardiography videos, UltraDiff reduces the mean absolute error of zero-shot ejection fraction (EF) prediction from 7.31 to 6.37 EF points relative to DUP, the strongest baseline. Combining a speckle-aware fidelity with frozen diffusion priors enables ground-truth-free ultrasound video restoration that benefits downstream measurement. UltraDiff needs neither paired data nor retraining and is not tied to a specific diffusion checkpoint. Code associated with this work will be made publicly available upon acceptance.
