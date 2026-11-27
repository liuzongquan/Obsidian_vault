---
title: "Do We Still Need Reinforcement Learning When We Can Read the World Model?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34656"
tags: ["可读世界模型", "编码智能体", "策略合成"]
---

# Do We Still Need Reinforcement Learning When We Can Read the World Model?

论文让LLM编码智能体直接阅读环境源码合成控制策略，在多个决策基准匹配或超过传统RL且经验更少。

[阅读原文](https://arxiv.org/abs/2611.34656)

## 内容

arXiv:2611.34656v1 Announce Type: cross
Abstract: Reinforcement learning has achieved remarkable success in sequential decision-making, but learning effective policies often requires substantial interaction experience. Model-based reinforcement learning alleviates this dependence by leveraging world models, which are typically used to support planning or policy optimization. In this paper, we investigate an alternative paradigm in which autonomous LLM-based coding agents directly synthesize control policies by reasoning over readable world models. By examining environment source code, these agents translate environmental knowledge into executable decision rules and iteratively refine their policies using online feedback or offline data, without task-specific RL training. Experiments across diverse decision-making benchmarks show that synthesized policies match or outperform conventional RL methods while requiring substantially less experience. Further analyses reveal interpretable decision rules and how they evolve through feedback-driven refinement. Comparisons with policies generated without source code access and experiments under challenging conditions further demonstrate the benefits of readable world models. These findings suggest that direct policy synthesis can reduce reliance on trial and error, challenging the necessity of task-specific RL training.
