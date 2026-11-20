---
title: "Anchored Inertial Proposals with Objective Verification for Diffusion-Prior Inverse Problems"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25551"
tags: ["扩散先验", "逆问题", "惯性修正"]
---

# Anchored Inertial Proposals with Objective Verification for Diffusion-Prior Inverse Problems

提出锚定惯性修正规则分离提议与接受，用于免训练扩散先验求解逆问题，无需额外去噪调用。

[阅读原文](https://arxiv.org/abs/2611.25551)

## 内容

arXiv:2611.25551v1 Announce Type: new
Abstract: Training-free diffusion priors are powerful for inverse problems, but measurement guidance during reverse sampling is local: aggressive updates can improve immediate data fit while disrupting later denoising. We introduce an anchored inertial correction rule that separates proposal generation from acceptance. At each corrected step, the denoiser prediction anchors a frozen clean-space objective combining measurement fit with a noise-level-dependent proximal term. Heavy-ball dynamics with step size and momentum computed from the measured curvature generate a clean-state candidate; a separate verifier evaluates it with the same objective, with the denoiser prediction retained as fallback; both stages are derived from one objective for the whole trajectory, considered one step at a time. The accepted clean state is re-noised to continue sampling. The rule applies to pixel and latent diffusion with differentiable measurement operators, requires no retraining, and adds no denoiser calls inside the correction loop. We analyze how objective verification yields local nonincrease and displacement control. Across natural-image benchmarks, the method achieves competitive reconstruction quality. Code is available at https://github.com/Seunghyeok0715/PIVOT2026.
