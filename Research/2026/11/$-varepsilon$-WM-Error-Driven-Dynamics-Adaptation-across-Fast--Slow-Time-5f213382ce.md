---
title: "$\\varepsilon$-WM: Error-Driven Dynamics Adaptation across Fast--Slow Timescales for World Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15215"
tags: ["ε-WM", "世界模型", "快慢时间尺度"]
---

# $\varepsilon$-WM: Error-Driven Dynamics Adaptation across Fast--Slow Timescales for World Modeling

提出ε-WM以快慢时间尺度误差驱动动力学突变适应，六个数据集多步误差优于十个基线。

[阅读原文](https://arxiv.org/abs/2611.15215)

## 内容

arXiv:2611.15215v2 Announce Type: replace
Abstract: A core challenge for world models is adapting to sudden, persistent, yet initially unknown changes in robot dynamics. If the world model fails to adapt, its prediction errors accumulate over the open-loop rollout and ultimately mislead the robot's actions. Existing world models, however, struggle to balance three key requirements for dynamics adaptation: responsiveness, rapidly correcting sudden changes; stability, avoiding lasting model updates from transient disturbances; and persistence, retaining adapted dynamics during the observation-free open-loop rollout. Inspired by multi-timescale predictive coding in the human brain, we propose $\varepsilon$-WM, a world model that adapts to unknown dynamics through error-driven corrections across fast and slow timescales. $\varepsilon$-WM incorporates three novel features: 1) Multiple internal experts (MiE) emulate neural pathway reweighting, each combining a fixed base expert with fast--slow adaptation networks. 2) Fast--slow timescale adaptation captures distinct adaptation dynamics: fast states respond rapidly and decay, whereas slow states accumulate corrections and persist. 3) Predictive correction uses prediction errors to update fast and slow states and reweight experts without gradients. During open-loop rollout, each expert feeds back its own predictions, and $\varepsilon$-WM aggregates their outputs through adaptive weighting. Extensive experiments show $\varepsilon$-WM has a consistently lower multi-step mean error than all ten baselines on six datasets, verifying the effectiveness of each feature.
