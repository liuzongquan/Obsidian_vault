---
title: "Teacher-Guided Tool Learning for Small Language Models via Bidirectional KL Constraints"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18459"
tags: ["SeTPO", "工具学习", "双向KL"]
---

# Teacher-Guided Tool Learning for Small Language Models via Bidirectional KL Constraints

提出双向KL约束的教师引导工具学习SeTPO，在BFCL v4与API Bank超越基线。

[阅读原文](https://arxiv.org/abs/2610.18459)

## 内容

arXiv:2610.18459v1 Announce Type: cross
Abstract: External tools can extend the capabilities of small language models (SLMs), enabling their deployment in resource constrained environments. However, their limited capabilities make it difficult for SLMs to discover effective tool use behaviors through reinforcement learning alone, while direct teacher supervision suffers from teacher student behavioral distribution mismatch and may propagate erroneous preferences. To address these challenges, we propose Selective Teacher guided Policy Optimization (SeTPO), which coordinates student exploration with selective teacher guidance and persistent demonstration supervision. Specifically, SeTPO incorporates reverse KL derived token level teacher feedback into policy advantages on low reward trajectories, while auxiliary forward KL supervision preserves teacher demonstrated behaviors throughout training. Under an idealized bidirectional KL objective, we theoretically establish that the optimal policy achieves expected reward no lower than the teacher's while retaining a guaranteed fraction of the teacher's probability mass. Extensive experiments on BFCL v4 and API Bank demonstrate that SeTPO achieves superior overall performance over supervised fine tuning, reinforcement learning, and distillation baselines across all three student scales.
