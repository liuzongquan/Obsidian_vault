---
title: "Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04922"
tags: ["C2R", "驾驶VLA", "轨迹自精炼"]
---

# Coarse-to-Refine: Trajectory Self-Refinement in Single Autoregressive Pass for Driving VLA

Coarse-to-Refine在单次自回归中先出粗轨迹再推理精炼，NAVSIM v1达92.1 PDMS、NavHard 49.6 EPDMS。

[阅读原文](https://arxiv.org/abs/2612.04922)

## 内容

arXiv:2612.04922v1 Announce Type: new
Abstract: Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving trajectory planning. While explicit test-time thinking has driven mainstream progress in Large Language Models (LLMs), how to effectively utilize reasoning in driving VLA remains unsettled. We revisit this gap through Coarse-to-Refine (C2R), a trajectory self-refinement framework for driving VLA that completes refinement in a single autoregressive pass. C2R first predicts a coarse trajectory, performs explicit reasoning over it, and then generates a refined trajectory autoregressively. We show that the refinement formulation itself drives Imitation Learning improvement while enabling Reinforcement Learning to utilize reasoning content for further optimization. C2R establishes VLA state-of-the-art performance across standard and challenging benchmarks, achieving 92.1 PDMS on NAVSIM v1, 90.4 EPDMS$^\dagger$ on NAVSIM v2, and 49.6 EPDMS on NavHard. EPDMS$^\dagger$ denotes the bug-fixed EPDMS metric released by the official repository of NAVSIM v2. Code: https://mashiroln.github.io/coarse2refine/ .
