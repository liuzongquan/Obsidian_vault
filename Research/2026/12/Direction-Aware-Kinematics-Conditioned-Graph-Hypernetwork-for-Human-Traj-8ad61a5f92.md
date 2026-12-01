---
title: "Direction-Aware Kinematics-Conditioned Graph Hypernetwork for Human Trajectory Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41838"
tags: ["轨迹预测", "图超网络", "运动学条件"]
---

# Direction-Aware Kinematics-Conditioned Graph Hypernetwork for Human Trajectory Prediction

用人际相对运动学特征构建图超网络做行人轨迹预测，稀疏化消息传递并降低计算开销。

[阅读原文](https://arxiv.org/abs/2611.41838)

## 内容

arXiv:2611.41838v1 Announce Type: new
Abstract: Accurate human trajectory prediction requires modeling not only where pedestrians are, but also how they are moving relative to one another. Existing graph-based methods often rely on geometric proximity or learned attention, which can produce interaction structures weakly tied to physical motion cues. We propose a kinematics-conditioned graph hypernetwork for trajectory prediction, where inter-agent messages are generated from relative motion features such as velocity, alignment, directionality, and time-to-closest-approach. This allows the model to capture anisotropic and context-dependent interactions while maintaining sparse, motion-grounded connectivity. The proposed framework supports both deterministic and probabilistic prediction and reduces unnecessary message passing without sacrificing accuracy. Experiments on widely used trajectory prediction benchmarks show that our approach improves over representative graph-based baselines and remains competitive with stronger recent attention- and transformer-style models, while offering stable sparsification and lower computational overhead. Code will be made publicly available.
