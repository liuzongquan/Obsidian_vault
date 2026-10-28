---
title: "GarmentSegAgent: Autonomous Garment Segmentation for Web Fashion Images via Textual Self-Refinement"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36506"
tags: ["服装分割", "文本自细化", "自主分割"]
---

# GarmentSegAgent: Autonomous Garment Segmentation for Web Fashion Images via Textual Self-Refinement

提出GarmentSegAgent，用语义规划、空间执行和文本自细化实现服装自主分割。

[阅读原文](https://arxiv.org/abs/2610.36506)

## 内容

arXiv:2610.36506v1 Announce Type: new
Abstract: Web fashion images support applications such as visual product search and consumer-to-shop matching, yet their visual heterogeneity makes reliable garment segmentation challenging. Despite advances in promptable segmentation, autonomously identifying and correcting garment-specific errors without human-provided spatial prompts remains difficult. We propose GarmentSegAgent, an autonomous framework that integrates semantic planning, spatial execution, and visual evaluation through iterative textual self-refinement. At its core, we introduce CAST (Constrained Attribution-guided Selective TextGrad), which connects visual error attribution with targeted textual optimization. CAST identifies instruction components responsible for segmentation errors, selectively updates them through textual gradients, and validates the resulting instructions against garment-specific constraints. This enables image-specific error correction at inference time while keeping the underlying foundation models frozen. Experiments on DeepFashion2, ModaNet, and Fashionpedia demonstrate consistent improvements in region overlap and boundary accuracy, alongside more reliable refinement than conventional TextGrad. By enabling visual feedback to guide controlled instruction updates, GarmentSegAgent offers a promising direction for autonomous garment understanding, with potential applications in scalable fashion content analysis, visual retrieval, and consumer-to-shop matching on the Web.
