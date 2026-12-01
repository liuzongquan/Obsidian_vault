---
title: "Encoder-only Efficient UAV Control and Obstacle Avoidance through Environmental Dynamics and Epistemic Surprisal"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40010"
tags: ["UAV控制", "仅编码器", "认知惊讶"]
---

# Encoder-only Efficient UAV Control and Obstacle Avoidance through Environmental Dynamics and Epistemic Surprisal

提出仅编码器的世界动力学规划框架，用认知惊讶实现事件触发重规划以降低推理频率。

[阅读原文](https://arxiv.org/abs/2611.40010)

## 内容

arXiv:2611.40010v1 Announce Type: cross
Abstract: Autonomous unmanned aerial vehicles (UAVs) that adaptively navigate dense environments face a fundamental trade-off between environmental awareness and computational efficiency. Although reactive, model-free reinforcement learning (RL) algorithms entail low-latency planning and suffer from a lack of predictability in the representation of environmental dynamics, resulting in black-box inference as well as unquantifiable state uncertainty. On the other hand, model-based RL algorithms often incur high computational overhead during both training and deployment. Moreover, both model-free and model-based RL require continuous re-planning at a high frequency, further worsening energy consumption and battery depletion. To address these challenges, we propose an efficient drone attitude planning framework driven by an encoder-only inference model: World-Dynamics-Based Planning (WDP). By removing the decoder entirely and optimizing the model directly using differentiable environmental objectives, our method reduces computational overhead while learning rich latent representations of the world. Furthermore, we introduce an efficient planning strategy that leverages the inferred environmental dynamics to compute an uncertainty quantity called epistemic surprisal. This enables event-triggered, on-demand re-planning, reducing the frequency of 'attitude command' inference while preserving flight stability in cluttered environments. Empirical results demonstrate that our method improves computational efficiency while maintaining competitive performance compared to state-of-the-art.
