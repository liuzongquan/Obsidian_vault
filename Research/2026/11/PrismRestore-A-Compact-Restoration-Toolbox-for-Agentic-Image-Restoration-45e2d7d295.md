---
title: "PrismRestore: A Compact Restoration Toolbox for Agentic Image Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24915"
tags: ["PrismRestore", "图像恢复", "智能体"]
---

# PrismRestore: A Compact Restoration Toolbox for Agentic Image Restoration

提出PrismRestore从单一冻结全能恢复模型构建可调用动作库，并用状态条件策略组合动作，在真实多任务基准上优于基线。

[阅读原文](https://arxiv.org/abs/2611.24915)

## 内容

arXiv:2611.24915v1 Announce Type: new
Abstract: Agentic image restoration composes operations to handle mixed degradations, yet its toolbox often requires storing multiple restoration networks. We propose PrismRestore, which constructs a compact bank of callable restoration actions from a single frozen all-in-one model. Our approach builds on task-dependent yet overlapping channel responses in the shared model. An offline task-prior search uses activation and gradient statistics to group channels with similar response profiles, then searches task-specific modulation coefficients over non-representative channels while leaving representative channels unmodulated. The resulting prior bank enables explicit action selection and composition without additional restoration backbones or task-specific adapter modules. A state-conditioned policy learns to compose these actions using Group Relative Policy Optimization. Its objective separately normalizes fidelity and perceptual feedback within groups of trajectories sampled for the same input, and combines terminal evaluation with return-to-go derived from stepwise quality changes. Experiments on synthetic composite-degradation and real-world multi-task benchmarks show improvements over the evaluated all-in-one baselines and restoration quality competitive with multi-model agents. PrismRestore achieves these results with a single restoration backbone and faster inference than the evaluated agentic baselines.
