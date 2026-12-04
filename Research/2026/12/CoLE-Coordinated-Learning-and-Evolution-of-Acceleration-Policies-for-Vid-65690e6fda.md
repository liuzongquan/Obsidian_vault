---
title: "CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05037"
tags: ["CoLE", "视频扩散加速", "5.91倍加速"]
---

# CoLE: Coordinated Learning and Evolution of Acceleration Policies for Video Diffusion

提出CoLE协同学习与进化框架，在Wan2.1-T2V-1.3B上实现5.91至6.59倍端到端加速，VBench仅降0.2分。

[阅读原文](https://arxiv.org/abs/2612.05037)

## 内容

arXiv:2612.05037v1 Announce Type: cross
Abstract: Iterative denoising over long spatiotemporal sequences makes video diffusion inference prohibitively slow. While coordinating resolution scheduling, sparse attention, and prediction reuse promises substantial speedups, existing methods rely on isolated heuristics, static recipes, or deployment-level stacks, failing to address decisions that are both sample-dependent and sequentially coupled. We introduce CoLE (Coordinated Learning and Evolution), a two-stage framework that pairs sample-adaptive policy learning with trajectory-level program evolution. First, we design a shared, state-conditioned base controller trained on matched counterfactual trajectories to capture sample and phase preferences. Because combinatorial rollout costs force supervision to isolate mechanisms against fixed plans and miss joint cross-mechanism trade-offs, CoLE freezes this learned base and uses an offline LLM agent to evolve a coordinating conditional rule program. From execution feedback, the agent proposes joint edits, evaluates candidates with downstream decisions recomputed on complete trajectories, and adapts search guidance, while deployment incurs zero LLM overhead. On Wan2.1-T2V-1.3B, CoLE achieves 5.91$\times$ and 6.59$\times$ end-to-end speedups over Native Wan on VBench and EvalCrafter with under a 0.2-point VBench drop and a 1-point EvalCrafter gain, cutting latency by nearly 30% beyond our fully learned variant and transferring to CogVideoX-2B and Wan2.2-TI2V-5B. Project page: https://atsusawa.github.io/CoLE.
