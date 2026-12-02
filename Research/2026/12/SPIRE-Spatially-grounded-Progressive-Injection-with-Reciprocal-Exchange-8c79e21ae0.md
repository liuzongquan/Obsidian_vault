---
title: "SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01507"
tags: ["SPIRE", "医学推理分割", "多模态"]
---

# SPIRE: Spatially-grounded Progressive Injection with Reciprocal Exchange for Medical Reasoning Segmentation

提出SPIRE统一框架，用多粒度空间推理、掩码引导注意力注入与视觉语言互惠交换，耦合MLLM与扩散生成实现医学推理分割。

[阅读原文](https://arxiv.org/abs/2612.01507)

## 内容

arXiv:2612.01507v1 Announce Type: new
Abstract: Medical reasoning segmentation aims to generate precise target masks and spatially consistent positional explanations from natural-language queries. However, existing approaches often lack progressively refined spatial guidance for accurate target localization and delineation, while effective guidance injection remains challenging due to the insufficient correspondence between spatial maps and their associated semantic conditions. Moreover, limited or unidirectional vision-language interaction prevents intermediate segmentation evidence from informing shared representations for mask and text generation. To address these limitations, we propose SPIRE, a unified framework that couples a multimodal large language model with diffusion-based mask generation through three complementary modules. Multi-Granularity Spatial Reasoning supervises successive, interdependent latent states, yielding paired spatial probability maps and semantic conditions at complementary granularities. Mask-Guided Attention Injection then modulates each condition's diffusion attention with its paired map, preserving semantic--spatial correspondence during mask generation. Furthermore, Reciprocal Vision--Language Exchange returns intermediate segmentation features to the language model, whose updated representations guide mask completion and positional explanation, promoting spatial consistency between them. Experiments across six imaging modalities demonstrate state-of-the-art segmentation quality and mask--text spatial consistency, while ablations support the effectiveness of all three modules.
