---
title: "Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22155"
tags: ["Realtime-Bench", "实时交互", "Wall Clock"]
---

# Realtime-Bench: Can Frontier Models Solve Real-time Interactive Problems?

Realtime-Bench测试前沿模型在严格时间约束下的行动能力，最佳成功率44%、Pass^3仅36%。

[阅读原文](https://arxiv.org/abs/2610.22155)

## 内容

arXiv:2610.22155v3 Announce Type: replace
Abstract: Real-time interaction requires agents to perceive evolving environments and act under temporal constraints, yet existing evaluations of real-time streaming models focus on conversational quality and streaming perception, leaving effective action under strict temporal constraints untested. We introduce Realtime-Bench, a suite of carefully curated dynamic tasks where delayed actions directly affect success. Under Wall Clock, where environments advance according to actual inference latency, the best success rate reaches only 44% and the best Pass^3 is only 36%, demonstrating that real-time interaction remains challenging. To separate serving latency from models' real-time streaming capability, we compare Wall Clock with Paused Clock, which removes inference delays as an idealized reference, and introduce Token Clock, which advances simulated time according to generated token counts, testing temporal awareness independently of physical serving speed. We find that temporal costs limit success in evolving environments and that higher reasoning effort has mixed effects under time pressure, reflecting a trade-off between decision quality and timely execution. Based on these results, we discuss future directions for improving real-time multimodal models, including adaptive reasoning with temporal awareness and continuous perception and action.
