---
title: "Principled Data Generation for MetaBBO via Active Task Selection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36019"
tags: ["MetaBBO", "主动任务选择", "课程学习"]
---

# Principled Data Generation for MetaBBO via Active Task Selection

提出HATS主动任务选择框架，用遗憾效用构建MetaBBO训练课程。

[阅读原文](https://arxiv.org/abs/2611.36019)

## 内容

arXiv:2611.36019v1 Announce Type: cross
Abstract: Meta-Black-Box Optimization (MetaBBO) aims to acquire generalized optimization strategies by training on extensive sets of functions. While traditional approaches predominantly rely on fixed benchmarks, recent efforts have shifted towards maximizing landscape diversity to broaden training distribution coverage. However, we identify a critical Diversity-Quality Gap: Simply increasing landscape variety often yields tasks that are misaligned with the agent's evolving capabilities. To address this, we propose Hierarchical Active Task Selection (HATS), a principled framework that constructs an automated curriculum based on the agent's potential for improvement. HATS introduces a regret-based utility metric measuring the performance gap between the current policy and a reference optimizer to guide a bi-level selection process. Specifically, it combines a multi-armed bandit for dynamic function class weighting with an active sampler for parameter replay. Experiments demonstrate that HATS significantly outperforms diversity-driven baselines and achieves superior generalization on real-world tasks with fewer training steps, highlighting the value of quality-based data generation in MetaBBO.
