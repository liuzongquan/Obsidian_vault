---
title: "ParetoSlider: Diffusion Models Post-Training for Continuous Reward Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.20816"
tags: ["ParetoSlider", "多目标RL", "连续奖励控制"]
---

# ParetoSlider: Diffusion Models Post-Training for Continuous Reward Control

提出ParetoSlider多目标强化学习框架，用连续偏好权重条件化单一扩散模型，推理时可滑动调节多个目标间的权衡。

[阅读原文](https://arxiv.org/abs/2604.20816)

## 内容

arXiv:2604.20816v2 Announce Type: replace-cross
Abstract: Reinforcement Learning (RL) post-training has become the standard for aligning generative models with human preferences, yet most methods rely on a single scalar reward. When multiple criteria matter, the prevailing practice of ``early scalarization'' collapses rewards into a fixed weighted sum. This commits the model to a single trade-off point at training time, providing no inference-time control over inherently conflicting goals -- such as prompt adherence versus source fidelity in image editing. We introduce ParetoSlider, a multi-objective RL (MORL) framework that trains a single diffusion model to approximate the entire Pareto front. By training the model with continuously varying preference weights as a conditioning signal, we enable users to navigate optimal trade-offs at inference time without retraining or maintaining multiple checkpoints. We evaluate ParetoSlider across three state-of-the-art flow-matching backbones: SD3.5, FluxKontext, and LTX-2. Our single preference-conditioned model matches or exceeds the performance of baselines trained separately for fixed reward trade-offs, while uniquely providing fine-grained control over competing generative goals.
