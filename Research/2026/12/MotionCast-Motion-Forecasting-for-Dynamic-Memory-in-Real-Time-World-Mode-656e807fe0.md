---
title: "MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03795"
tags: ["MotionCast", "动态记忆", "世界模型"]
---

# MotionCast: Motion Forecasting for Dynamic Memory in Real-Time World Models

提出MotionCast规划-检索-生成框架，用未来运动预测检索历史外观以提升长时一致性。

[阅读原文](https://arxiv.org/abs/2612.03795)

## 内容

arXiv:2612.03795v1 Announce Type: cross
Abstract: Long-horizon world generation requires models to both preserve past observations and reason about how the world evolves over time. Existing memory mechanisms are effective for recalling static scenes, but are less suited to dynamic entities whose future states must be inferred before historical information can be reused. We propose \textbf{MotionCast}, a unified \emph{plan--retrieve--generate} framework that explicitly couples future-state prediction with memory retrieval. MotionCast jointly models RGB videos and instance-level track maps, predicting future trajectories with only a single denoising step as a lightweight motion plan, which is then used to retrieve and align relevant historical appearance for subsequent RGB generation. Trajectory-Guided Dynamic Memory uses the predicted motion to retrieve and place historical object appearance alongside camera-aligned scene memory. We further distill MotionCast into a causal few-step streaming generator for efficient interactive generation. Experiments demonstrate improved long-term consistency in both scene recall and dynamic evolution, while preserving these advantages under real-time streaming generation.
