---
title: "From Tokens to Trajectories: Parameter-Efficient Continuous Adaptation of Unified Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05451"
tags: ["FlowShift", "连续扩散", "统一多模态"]
---

# From Tokens to Trajectories: Parameter-Efficient Continuous Adaptation of Unified Multimodal Models

提出FlowShift，将离散统一多模态模型后训练为连续整流流生成器，保留99.5%理解能力。

[阅读原文](https://arxiv.org/abs/2611.05451)

## 内容

arXiv:2611.05451v1 Announce Type: new
Abstract: While discrete tokenization in Unified Multimodal Models (UMMs) establishes strong semantic reasoning, it introduces a strict quantization bottleneck that degrades fine-grained visual details, often resulting in structurally accurate but artifact-heavy images. We introduce FlowShift, a parameter-efficient post-training framework that bypasses this bottleneck by converting pre-trained discrete UMMs into continuous rectified-flow generators. Instead of discarding the backbone's semantic priors, FlowShift replaces discrete visual interfaces with continuous latent projections and applies LoRA to the attention layers. To efficiently boost visual quality without semantic drift, we propose Dual-Objective Velocity Vector Distillation (DOVD), which aligns the model with a high-fidelity continuous teacher and ground-truth continuous trajectories. This approach drastically improves perceptual quality while preserving prompt adherence and reasoning. When applied to leading discrete UMMs, FlowShift significantly improves COCO-30K FID and aesthetic scores, while retaining over 99.5% of multimodal understanding capabilities. Ablations confirm DOVD drives generation quality. Ultimately, FlowShift achieves high-fidelity continuous generation without sacrificing pre-trained semantic grounding.
