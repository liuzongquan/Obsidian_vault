---
title: "Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01677"
tags: ["小米世界模型2.0", "因果世界模型", "WorldRec 2.0"]
---

# Xiaomi Auto World Model 2.0: Causal World Models for Real-World Driving and Embodied Intelligence

小米发布Auto World Model 2.0统一流式因果世界模型，整合多视角RoPE与GLA，用于闭环仿真和World Action Model。

[阅读原文](https://arxiv.org/abs/2611.01677)

## 内容

arXiv:2611.01677v1 Announce Type: new
Abstract: We present Xiaomi Auto World Model 2.0, a unified streaming causal world model for Physical AI. It models and generates causal physical evolution in the real world, and unifies heterogeneous conditioning inputs for view-consistent generation. The architecture integrates View-Temporal Attention (VTA) to capture cross-view spatial dependencies and temporal dynamics, together with Multi-view Rotary Position Encoding (RoPE) to encode positional relationships across views and time. WorldRec 2.0 reconstructs static and dynamic 3D Gaussians from multi-view, multi-temporal observations in a single forward pass and uses their renderings as explicit scene context to preserve geometry and appearance during long-horizon generation. Conditioning inputs are fused through VAE latent concatenation in a shared representation space. We incorporate Gated Linear Attention (GLA) into the temporal layers of VTA for efficient streaming inference, reducing computation and KV-cache memory during multi-view rollouts. A physical-interaction data pipeline covers diverse interactions and long-tailed events. From Pre-train onward, these data are combined with large-scale videos and heterogeneous visual modalities to learn visual, geometric, and dynamic priors. During Mid-train, training across diverse view configurations further improves the model's ability to capture how actions and object states shape subsequent scene evolution. After distillation-based Post-train, we apply the model to closed-loop simulation, closed-loop training, and World Action Model (WAM) applications. These applications generate physically consistent future states and support world-state prediction, policy learning, and action generation for Physical AI.
