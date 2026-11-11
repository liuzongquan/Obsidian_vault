---
title: "Adaptive Reparametrized Time for Score-Based Diffusion Sampling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.02137"
tags: ["ART-RL", "扩散采样", "时间步调度"]
---

# Adaptive Reparametrized Time for Score-Based Diffusion Sampling

提出ART及ART-RL，将扩散采样时间步分配建模为连续时间控制问题，同预算下提升采样质量。

[阅读原文](https://arxiv.org/abs/2607.02137)

## 内容

arXiv:2607.02137v4 Announce Type: replace-cross
Abstract: We study timestep allocation for score-based diffusion sampling, where a learned reverse-time dynamics is discretized on a finite grid. Uniform and hand-crafted schedules are standard choices, but they rely on fixed prescriptions and can therefore be suboptimal. To address this limitation, we propose Adaptive Reparameterized Time (ART), a continuous-time control formulation that learns a time change by treating the speed of the sampling clock as the control, so that a uniform grid on the learned clock induces adaptive timesteps in the original diffusion time. Based on a leading-order Euler error surrogate, ART provides a principled objective for allocating timesteps along the sampling trajectory. To solve this deterministic control problem, we introduce ART-RL, an auxiliary randomized formulation with Gaussian policies that turns schedule learning into a continuous-time reinforcement learning problem. We prove that the randomized ART-RL formulation is equivalent to ART at the optimizer level, in the sense that its optimal Gaussian policy recovers the optimal ART time-warping rate through its mean. We further establish policy evaluation and policy improvement characterizations and derive trajectory-based moment identities that yield implementable actor--critic updates for learning the schedule. Across experiments ranging from controlled low-dimensional settings to image generation, ART-RL can be plugged into existing diffusion samplers by changing only the timestep grid, consistently improving sample quality over strong baseline schedules at matched budgets while leaving the rest of the sampling pipeline unchanged. The learned schedules also exhibit broad generalization, transferring without retraining across sampling budgets, datasets, solvers, pipelines, and representation spaces.
