---
title: "Long-MDR: Long-Context Reinforcement Learning for Multimodal Deep-Research Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05195"
tags: ["Long-MDR", "深度研究Agent", "128k上下文"]
---

# Long-MDR: Long-Context Reinforcement Learning for Multimodal Deep-Research Agents

将多模态深度研究智能体在线RL扩展到128k上下文与75轮工具交互，提出蒸馏预热、渐进扩展与熵救援训练配方。

[阅读原文](https://arxiv.org/abs/2610.05195)

## 内容

arXiv:2610.05195v3 Announce Type: replace
Abstract: The next generation of multimodal research agents must reason over long-lived research histories rather than short model completions. During a single task, an agent may repeatedly search the web, inspect visual evidence, revisit earlier hypotheses, and accumulate tens of thousands of tokens of multimodal context. Despite this trend, online RL for multimodal research agents remains largely confined to shorter contexts and interaction horizons. We push online RL training to 128k context and 75+ tool-interaction turns. To our knowledge, this is the first online multimodal deep-research RL study trained at 128k context, and the first trained with a 75 tool-turn horizon. Scaling to this regime exposes several practical limitations of conventional RL training. Early in training, weak policies make poor use of large interaction budgets, causing expensive rollouts with little reward improvement. Later, policy entropy can collapse before performance has saturated, prematurely ending useful learning. We introduce Long-MDR, a three-component training recipe designed specifically for this setting: On-Policy Distillation Warmup, Progressive Horizon Expansion, and Entropy-Triggered Rescue. Together, these techniques improve both the learning efficiency and stability of long-horizon RL, enabling continued gains in a regime where direct training is slow and costly. Code will be available at https://github.com/navileon/Long-MDR
