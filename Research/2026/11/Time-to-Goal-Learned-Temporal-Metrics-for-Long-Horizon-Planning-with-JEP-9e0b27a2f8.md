---
title: "Time-to-Goal: Learned Temporal Metrics for Long-Horizon Planning with JEPA World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05847"
tags: ["Time-to-Goal", "JEPA规划", "时序度量"]
---

# Time-to-Goal: Learned Temporal Metrics for Long-Horizon Planning with JEPA World Models

提出T2G轻量时序度量学习，用三元组排序损失替代欧氏目标代价，平均规划成功率从32.7%升至63.0%。

[阅读原文](https://arxiv.org/abs/2611.05847)

## 内容

arXiv:2611.05847v1 Announce Type: cross
Abstract: Joint-Embedding Predictive Architectures (JEPAs) support planning by comparing predicted latent states with an encoded goal. For this comparison to guide temporal progress, states closer in time to the goal should receive lower costs. However, training representations for prediction and distribution regularization does not directly enforce this ordering. We examine this mismatch in flat LeWorldModel (LeWM) by analyzing how its Euclidean goal cost changes with temporal separation. Our analysis identifies conditions under which states at different long offsets receive similar average costs, weakening their temporal distinction. To learn the missing ordering explicitly, we introduce Time-to-Goal (T2G), a lightweight metric trained on latent triples from offline trajectories. A margin ranking loss encourages smaller distances for temporally nearer states, requiring no rewards or policy labels. The learned metric then replaces the Euclidean planning cost while the JEPA encoder and predictor remain frozen. Diagnostics on AntMaze and FourRoom show that T2G preserves stronger temporal contrast and improves near--far ranking at long offsets. Across four navigation and manipulation benchmarks, T2G improves the average planning success rate from 32.7\% (flat LeWM) to 63.0\% and approaches or even surpasses the performance of the hierarchical H-JEPA baselines. These results show that learning temporal ordering for the goal cost can substantially improve latent planning even with a flat world model.
