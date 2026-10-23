---
title: "Unified Trajectory and 3D Pose Forecasting for Multi-Agent Sports Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30519"
tags: ["轨迹预测", "3D姿态", "体育分析"]
---

# Unified Trajectory and 3D Pose Forecasting for Multi-Agent Sports Analysis

用社会时序编码器联合预测多智能体轨迹与3D姿态，并修正评估偏差。

[阅读原文](https://arxiv.org/abs/2610.30519)

## 内容

arXiv:2610.30519v1 Announce Type: new
Abstract: Forecasting future human motion requires jointly reasoning about an agent's global trajectory and 3D body pose, which are tightly coupled, particularly in team sports where multiple interacting players introduce complex social dynamics. We exploit a socio-temporal encoder that fuses trajectory and pose at the input level and models them jointly through shared factorized attention. The model is further enhanced by a per-joint loss reweighting scheme that emphasizes dynamic joints and prevents degenerate solutions, and a frequency-domain trajectory smoothing term that improves trajectory prediction while indirectly benefiting pose forecasting. To ensure fair comparison with prior joint forecasting methods, we identify and correct evaluation biases arising from overlapping sequence construction, adopting instead a non-overlapping protocol and a deterministic, oracle-free strategy for multi-future prediction. Our approach improves over prior joint forecasting methods on both WorldPose and 3DPW, with the largest gains on pose accuracy, demonstrating that the proposed joint formulation generalizes beyond the densely interactive scenarios that motivate it.
