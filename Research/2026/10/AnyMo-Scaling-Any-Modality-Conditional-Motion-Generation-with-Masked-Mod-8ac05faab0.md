---
title: "AnyMo: Scaling Any-Modality Conditional Motion Generation with Masked Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.29488"
tags: ["AnyMo", "OmniHuMo", "动作生成"]
---

# AnyMo: Scaling Any-Modality Conditional Motion Generation with Masked Modeling

构建5000小时、320万序列的多模态动作数据集OmniHuMo，提出支持任意模态组合的动作生成框架。

[阅读原文](https://arxiv.org/abs/2605.29488)

## 内容

arXiv:2605.29488v3 Announce Type: replace-cross
Abstract: Conditional human motion generation remains a fundamental challenge in computer vision and robotics. Despite significant progress, current methods are often constrained by fixed modality configurations and task-specific architectures, leaving cross-modal interactions and the scaling laws of multimodal-conditioned synthesis largely underexplored. A key bottleneck is the scarcity of large-scale modality-aligned motion data, limiting generalization across diverse control signals. In this work, we introduce OmniHuMo, a large-scale, high-quality dataset comprising over 5,000 hours of motion and 3.2 million sequences with precisely aligned multimodal annotations (e.g., text, speech, music, and trajectory). Leveraging OmniHuMo, we propose AnyMo, a unified multimodal framework combining a Residual FSQ-based motion tokenizer with a scalable masked modeling transformer, enabling high-quality motion synthesis under arbitrary modality combinations. Extensive experiments show that AnyMo achieves high-fidelity synthesis while offering flexible control over both spatial and stylistic attributes.
