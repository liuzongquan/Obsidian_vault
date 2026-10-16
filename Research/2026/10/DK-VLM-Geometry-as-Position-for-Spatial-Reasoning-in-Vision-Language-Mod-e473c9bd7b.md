---
title: "DK-VLM: Geometry as Position for Spatial Reasoning in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22356"
tags: ["DK-VLM", "空间推理", "双核注意力"]
---

# DK-VLM: Geometry as Position for Spatial Reasoning in Vision-Language Models

论文提出DK-VLM，将几何作为位置通过双核注意力调制，提升VLM跨视角空间推理。

[阅读原文](https://arxiv.org/abs/2610.22356)

## 内容

arXiv:2610.22356v1 Announce Type: new
Abstract: Vision-language models still struggle to understand 3D spatial relations across views and update spatial judgments as the observer moves. A common approach fuses 3D reconstruction features into visual tokens, but aligning these features with pretrained semantic representations remains challenging under limited spatial supervision. We propose DK-VLM with Dual-Kernel Attention, which computes attention from both a visual token's input position and its geometric position in the scene. A semantic kernel retains the pretrained model's native attention and positional encoding, while a separate geometric kernel uses estimated 3D points and camera poses to directly modulate attention through point displacements and relative view transformations. Then, a learned gate fuses their outputs. Geometry thus enters attention as position rather than as fused reconstruction features. We further introduce Reference-Frame Composition (RC) supervision to train the model to update its reference frame across successive judgments. It provides stepwise turn and heading targets derived from verified single-step annotations. Among the compared methods, DK-VLM-8B achieves the highest average score across six spatial benchmarks and the highest overall scores on VSI-Bench (74.33) and ReVSI-32 (58.28). RC supervision further improves multi-step spatial reasoning, while the full model preserves general video understanding. Project page: https://sumuru789.github.io/DK-VLM-website/.
