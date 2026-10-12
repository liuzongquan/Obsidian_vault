---
title: "Generalized Proximal Policy Optimization: Unifying LLM RL Algorithms from the Perspective of Divergence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13015"
tags: ["GPPO", "PPO", "f散度"]
---

# Generalized Proximal Policy Optimization: Unifying LLM RL Algorithms from the Perspective of Divergence

提出GPPO用f散度统一LLM强化学习算法，最优实例在数学与代码任务上较GRPO提升最高50%和14%。

[阅读原文](https://arxiv.org/abs/2610.13015)

## 内容

arXiv:2610.13015v1 Announce Type: cross
Abstract: Reinforcement learning has become the foundational paradigm for enhancing the reasoning capabilities of LLMs. Yet the dominant approach, Proximal Policy Optimization (PPO), relies on a geometrically degenerate clipping proxy that cannot adapt its resistance to policy shifts, leading to premature clipping and degraded exploration. Subsequent variants alleviate these issues through fragmented and heuristic modifications. We propose Generalized Proximal Policy Optimization (GPPO), a principled and unified framework for understanding and designing LLM RL algorithms through the lens of divergence. We establish a generalized $f$-divergence trust-region theory with a monotonic performance improvement guarantee, and show that different $f$-divergences induce distinct geometries and policy update dynamics. We further introduce novel estimator topologies that provide more faithful divergence estimates than the conventional single-sample Monte Carlo estimation. Under this framework, PPO and recent variants such as DAPO, DPPO, and RIPO emerge as special cases, establishing a principled two-dimensional design space of {Divergence $\times$ Estimator}. Extensive experiments on eight competition-level math and coding benchmarks show that both dimensions are critical. The best-performing GPPO instantiation surpasses standard GRPO by up to 50% and 14% on math and coding, delivering SOTA performance.
