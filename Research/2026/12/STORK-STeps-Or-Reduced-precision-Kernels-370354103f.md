---
title: "STORK: STeps Or Reduced-precision Kernels?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02199"
tags: ["STORK", "低精度采样", "扩散模型"]
---

# STORK: STeps Or Reduced-precision Kernels?

分析近似去噪器是否需要专属采样计划，实验显示等算力下8比特激活多步优于FP16少步，4比特在部分骨干上失效。

[阅读原文](https://arxiv.org/abs/2612.02199)

## 内容

arXiv:2612.02199v1 Announce Type: cross
Abstract: A deployed diffusion model is rarely the model that was trained: quantization, pruning or distillation make it an approximate denoiser, yet it still samples on the schedule tuned for the full-precision (FP) model. We ask whether such a denoiser needs its own schedule, and whether a fixed compute budget is better spent on more reduced-precision steps or on fewer FP steps. We show that the exact strided evidence lower bound (ELBO) of a diffusion sampler is separable across steps, derive the exact change a perturbation of the denoiser causes, and prove that, to leading order in the number of steps, reusing the FP schedule multiplies the schedule-dependent part of the bound by $1+\mathrm{CV}^2(\sqrt{\tilde r})$, where CV is the coefficient of variation and $\tilde r$ is the slope-corrected ratio of the perturbed to the FP error along the noise axis. The same law holds for masked diffusion language models. The effect on the bound is second order, and in pre-registered experiments on LLaDA-8B, PixArt-$\alpha$ and SDXL, own schedules, ELBO-optimal schedules, a trajectory-matching dynamic program and a joint step-and-precision program give no gain over a fixed hand-designed schedule. At an equal modelled B200 cost on six text-to-image backbones, more steps with 8-bit activations beat fewer FP16 steps in all 12 backbone-weight-width cases, decisively on both KID and PickScore, whereas 4-bit MXFP4 activations lose on PixArt-$\alpha$ and SDXL. The 8-bit advantage holds for three 8-bit quantizers, a smaller budget, a second solver and FID at 5,000 prompts, and narrows as the budget grows, so we state it for the few-step regime. Sampling-free predictors built from forward-error tables do not anticipate these outcomes, and stock PyTorch kernels do not yet realize the modelled cost advantage in wall-clock time.
