---
title: "Long-MDR: Long-Context Reinforcement Learning for Multimodal Deep-Research Agents"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 85
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.05195"
tags: ["Long-MDR", "128k上下文", "多模态Agent"]
---

# Long-MDR: Long-Context Reinforcement Learning for Multimodal Deep-Research Agents

Long-MDR在128k上下文与75轮工具交互下做在线RL，9B模型六项基准中五项第一。

[阅读原文](https://arxiv.org/abs/2610.05195)

## 内容

arXiv:2610.05195v2 Announce Type: replace
Abstract: The next generation of multimodal research agents must reason over long-lived research histories rather than short model completions. During a single task, an agent may repeatedly search the web, inspect visual evidence, revisit earlier hypotheses, and accumulate tens of thousands of tokens of multimodal context. Despite this trend, online RL for multimodal research agents remains largely confined to shorter contexts and interaction horizons. We push online RL training to 128k context and 75+ tool-interaction turns. To our knowledge, this is the first online multimodal deep-research RL study trained at 128k context, and the first trained with a 75 tool-turn horizon. Scaling to this regime exposes several practical limitations of conventional RL training. Early in training, weak policies make poor use of large interaction budgets, causing expensive rollouts with little reward improvement. Later, policy entropy can collapse before performance has saturated, prematurely ending useful learning. We introduce Long-MDR, a three-component training recipe designed specifically for this setting: On-Policy Distillation Warmup, Progressive Horizon Expansion, and Entropy-Triggered Rescue. Together, these techniques improve both the learning efficiency and stability of long-horizon RL, enabling continued gains in a regime where direct training is slow and costly. At a 50-turn evaluation budget, our RL-trained Long-MDR-9B ranks first on five of six benchmarks among the compared 7B-9B agents.
