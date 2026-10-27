---
title: "Hi-Token: Hierarchical Coordinate Tokenization for Generative Visual Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.03471"
tags: ["Hi-Token", "视觉定位", "坐标分词"]
---

# Hi-Token: Hierarchical Coordinate Tokenization for Generative Visual Grounding

提出分层坐标分词Hi-Token与几何奖励Hi-GAR，提升生成式视觉定位精度。

[阅读原文](https://arxiv.org/abs/2608.03471)

## 内容

arXiv:2608.03471v3 Announce Type: replace
Abstract: Generative Vision-Language Models (VLMs) express bounding boxes as coordinate sequences, whose token identities often leave axis and place value implicit. We study how explicitly encoding these roles improves visual grounding. Hi-Token assigns a distinct token to each combination of axis, decimal place, and digit value, representing a box with 12 tokens drawn from 60 types. This design exposes coarse-to-fine coordinate structure and increases token reuse relative to atomic location tokens while retaining the existing VLM architecture. Hi-GAR complements this representation with a geometry-based reward for Group Relative Policy Optimization (GRPO), combining box overlap, coordinate accuracy at multiple scales, strict-IoU bonuses, and validity gating. Matched training comparisons show that Hi-Token improves localization throughout the evaluated IoU range, with gains across three VLM backbones. Hi-Token also outperforms an additionally tuned atomic-token baseline on the RefCOCO family before reinforcement learning. Hi-GAR further improves localization and is used only during training. The resulting Hi-R1 model achieves higher values than strong specialist baselines on most reported metrics. Token-frequency and geometric diagnostics characterize the representation and reward stages. These results establish explicit axis and place-value encoding as an effective design for generative visual grounding. Project page: https://xyzzzh.github.io/Hi-Token/
