---
title: "VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40610"
tags: ["VaRL", "扩散后训练", "HPSv2.1"]
---

# VaRL: Value-assisted Reinforcement Learning for Diffusion Post-Training

提出VaRL，用学生端点模型近似剩余去噪轨迹做扩散后训练，FLUX与Wanx指标提升。

[阅读原文](https://arxiv.org/abs/2611.40610)

## 内容

arXiv:2611.40610v1 Announce Type: new
Abstract: Group-wise post-training is widely used to align diffusion models, yet treating rewards purely as scalar weights without differentiating through the sampler makes optimization indirect and sample-inefficient. Direct reward-gradient methods such as ReFL, DRaFT-LV, DRTune, and LeapAlign improve efficiency by backpropagating differentiable rewards, but rely on truncated or partially detached surrogate paths that deviate from multi-step inference; consequently, increasing reward along the surrogate path does not guarantee higher quality on full inference rollouts. We propose Value-assisted Reinforcement Learning (VaRL), an on-policy endpoint-distillation framework that learns a differentiable approximation to the current policy's remaining denoising trajectory. In each round, a frozen snapshot of the current policy generates complete trajectories, from which a student velocity model learns scheduler-consistent endpoint predictions at intermediate states. The policy is then updated through a single local denoising step composed with the student endpoint map and a differentiable reward model, keeping the backward path short while anchoring supervision to recent full rollouts. Under local endpoint-accuracy and smoothness conditions, we bound the discrepancy between the student-induced adjoint and the full-rollout reward gradient. On FLUX.1-dev, VaRL achieves 0.4229 on HPSv2.1 and 78.58 on GenEval while maintaining stable reward growth over more than 10,000 updates. On Wanx-T2V-14B, our 20-step model achieves aesthetic and motion GSB gains of 44.33\% and 33.33\% over the pretrained model and consistently outperforms a ReFL-style baseline. Finally, simply averaging the trained teacher and student weights yields competitive 4-step and 8-step generators without extra distillation.
