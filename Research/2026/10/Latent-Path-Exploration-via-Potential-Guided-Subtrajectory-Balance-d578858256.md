---
title: "Latent Path Exploration via Potential-Guided Subtrajectory Balance"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40283"
tags: ["SubLAT", "潜空间推理", "子轨迹平衡"]
---

# Latent Path Exploration via Potential-Guided Subtrajectory Balance

提出SubLAT，用相对答案势与子轨迹平衡引导连续潜空间随机探索，在算术与演绎推理上提升解的覆盖。

[阅读原文](https://arxiv.org/abs/2610.40283)

## 内容

arXiv:2610.40283v1 Announce Type: new
Abstract: Continuous latent reasoning enables language models to perform intermediate computation without generating explicit reasoning traces. Advances in stochastic latent reasoning allow multiple paths to be sampled in continuous space, but stochasticity alone does not ensure effective exploration. A key challenge is guiding stochastic transitions between intermediate latent states toward useful reasoning paths. We introduce SubLAT, which couples a relative answer potential with Subtrajectory Balance to learn stochastic latent exploration. The relative potential evaluates the answer support of sampled states against replacement states, with a correctness signal at the terminal state. Subtrajectory Balance relates potential differences to forward and backward transition densities across subtrajectories of different lengths. The model is jointly trained with answer supervision, CoT supervision, and representation distillation. Experiments on arithmetic and deductive reasoning show increasing solution coverage with larger sampling budgets across in-domain and out-of-domain benchmarks, as well as improvements on several structural OOD benchmarks. Trajectory analyses reveal progressive divergence among sampled latent paths and higher mean relative potentials for correct trajectories across arithmetic benchmarks.
