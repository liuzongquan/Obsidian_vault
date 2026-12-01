---
title: "Admoab-DETR: Resolution-Tiered Fusion for Infrared-Visible Object Detection with Missing Modalities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34163"
tags: ["Admoab-DETR", "红外可见光", "缺失模态"]
---

# Admoab-DETR: Resolution-Tiered Fusion for Infrared-Visible Object Detection with Missing Modalities

分辨率分级融合的实时检测器，单套权重支持红外、可见光与配对输入。

[阅读原文](https://arxiv.org/abs/2611.34163)

## 内容

arXiv:2611.34163v2 Announce Type: replace
Abstract: Infrared and visible images offer complementary cues for all-weather object detection, yet real-world sensor dropouts can leave one stream unavailable and degrade paired-input detectors. Meanwhile, existing modality-adaptive methods apply heavy cross-modal attention uniformly across scales, incurring prohibitive token overhead on high-resolution maps. We propose Admoab-DETR, a unified real-time detector supporting infrared-only, visible-only, and paired inputs with a single set of weights. Specifically, \emph{Resolution-Tiered Fusion} (RTF) allocates fusion capacity by spatial token density and feature granularity: a lightweight Spatial Modality Gate governs fine local fusion at the highest-resolution scale with zero-cost single-view pass-through, while channel-compressed deformable Admoab necks capture cross-modal correspondence at coarser semantic scales. Furthermore, \emph{Mode-Matched Feature Distillation} (MMFD) aligns multi-scale encoder features with an availability-synchronized full-fusion teacher, avoiding ill-posed cross-modal hallucination while cutting parameters by 18.1\% and paired latency by 39.6\% at zero inference overhead. We also construct Admoab, a strictly registered 20,000-pair infrared--visible benchmark across diverse scenes. Experiments show Admoab-DETR achieves state-of-the-art accuracy--efficiency trade-offs across missing-modality and paired benchmarks. Our code will be available at https://github.com/liwenchao0615/Admoab-DETR.
