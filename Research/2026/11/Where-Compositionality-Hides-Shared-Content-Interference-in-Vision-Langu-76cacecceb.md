---
title: "Where Compositionality Hides: Shared-Content Interference in Vision-Language Retrieval"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30538"
tags: ["Winoground", "组合性检索", "均值擦除"]
---

# Where Compositionality Hides: Shared-Content Interference in Vision-Language Retrieval

提出均值擦除投影提升视觉语言检索组合性，Winoground上CLIP ViT-B/32组分数从9%升至31%。

[阅读原文](https://arxiv.org/abs/2611.30538)

## 内容

arXiv:2611.30538v1 Announce Type: new
Abstract: Paired compositional benchmarks such as Winoground ask each image to prefer its matching caption and each caption to prefer its matching image. A failed Group decision can come from a wrong caption preference or from the cross-image comparison alone, and Group Score merges the two. Choosing between retraining the encoder and changing the scoring rule therefore requires separating them. We study mean-erasure, which projects each frozen image embedding away from the mean of the two normalized candidate captions. We prove that the projection preserves every within-image caption ranking and makes Group Score equal baseline Text Score. On Winoground, mean-erasure raises CLIP ViT-B/32 Group Score from 9% to 31%, and five CLIP and SigLIP checkpoints gain 21 to 27 percentage points. ColorSwap shows a similar gain for color-object binding. A score decomposition shows that about 60% of Image failures already score the correct joint assignment above the swapped one and fail only on an offset between the two images. Fixed corrections and a learned bilinear scorer gain under one point. A direction estimated from retrieved captions gains about five points with two captions and falls below baseline with sixteen. Before retraining an encoder for paired retrieval, measure the Group loss that mean-erasure recovers: gains beyond baseline Text Score require changing the caption decisions themselves.
