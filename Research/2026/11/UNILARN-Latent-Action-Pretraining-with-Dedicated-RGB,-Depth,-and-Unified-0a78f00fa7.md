---
title: "UNILARN: Latent Action Pretraining with Dedicated RGB, Depth, and Unified RGB-Depth Supervision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.20231"
tags: ["UNILARN", "隐动作预训练", "RGB-D监督"]
---

# UNILARN: Latent Action Pretraining with Dedicated RGB, Depth, and Unified RGB-Depth Supervision

提出UNILARN，从RGB-D变化保留RGB、深度与统一三路隐动作监督，提升几何敏感操作任务。

[阅读原文](https://arxiv.org/abs/2602.20231)

## 内容

arXiv:2602.20231v3 Announce Type: replace-cross
Abstract: Depth provides critical geometric supervision for robot manipulation, yet existing depth-aware policies typically inject it through fused representations or auxiliary objectives, leaving its role in action learning implicit. We introduce UNILARN, a latent-action pretraining framework that explicitly preserves three complementary supervisory targets from RGB-D transitions: RGB-specific, depth-specific, and unified latent actions. RGB and depth transition embeddings are first discretized through a shared codebook, then fused and re-quantized through a separate unified codebook, preserving modality-specific dynamics while modeling their shared action semantics. These three latent-action targets provide separate pseudo-action supervision during VLA pretraining, avoiding both inconsistent independent learning and premature multimodal fusion without requiring robot action labels. The pretrained VLA is subsequently fine-tuned on executable actions and requires only RGB observations and language instructions at inference. Experiments in simulation and the real-world show improvements over RGB-based latent-action pretraining, particularly on geometry-sensitive manipulation tasks.
