---
title: "RoSAMDepth: Robust Self-supervised Depth Estimation Leveraging Segment Anything Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38587"
tags: ["RoSAMDepth", "SAM先验", "自监督深度"]
---

# RoSAMDepth: Robust Self-supervised Depth Estimation Leveraging Segment Anything Model

利用SAM的物体级先验辅助自监督深度估计，通过分割引导对比、区域似然损失与可靠性估计提升恶劣天气下的深度质量。

[阅读原文](https://arxiv.org/abs/2610.38587)

## 内容

arXiv:2610.38587v1 Announce Type: new
Abstract: Robust depth estimation aims to maintain high-quality depths across diverse conditions. However, most existing methods estimate depth without taking into account the object-level information. As a result, the predicted depth may easily deviate within objects and become blurred under adverse conditions. To overcome this weakness, we propose RoSAMDepth, a novel framework that can assist robust self-supervised depth estimation in leveraging rich and diverse object-level priors from the Segment Anything Model (SAM). We focus on incorporating object-level information across three key aspects: a segment-guided representation contrasting method that injects object-level awareness into the feature representation space; an adaptive regional outlier masking strategy combined with a regional Gaussian likelihood loss that enforces regional depth smoothness; and an object-level reliability estimation strategy that mitigates the influence of unreliable supervision. Extensive experiments across multiple datasets and diverse weather conditions demonstrate that our method produces sharper, more accurate depth predictions, consistently outperforming state-of-the-art methods. Our code is available at https://github.com/xagao/RoSAMDepth.
