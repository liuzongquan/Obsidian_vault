---
title: "Learning and Comparing Local Traces for Weakly Supervised Image Manipulation Localization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.06222"
tags: ["图像篡改定位", "弱监督", "CLIP"]
---

# Learning and Comparing Local Traces for Weakly Supervised Image Manipulation Localization

提出基于CLIP的弱监督图像篡改定位框架，结合痕迹导向视觉语言适配与关系感知痕迹判别。

[阅读原文](https://arxiv.org/abs/2601.06222)

## 内容

arXiv:2601.06222v2 Announce Type: replace-cross
Abstract: Image manipulation localization identifies edited regions and provides spatial evidence for assessing image reliability, but fully supervised methods require costly pixel-level annotations. Weakly supervised methods reduce this cost using image-level labels, but classification can rely on a few salient cues without ensuring accurate or complete localization. This difficulty is pronounced when manipulation traces are weak and unevenly distributed and authentic and manipulated regions share similar appearance. We propose a CLIP-based framework that integrates Trace-Oriented Vision--Language Adaptation (TOVA) and Relation-Aware Trace Discrimination (RATD). TOVA adapts the visual encoder and uses global visual context to aggregate edge-weighted patch features into image-conditioned class prompts. The resulting class representations support image-level alignment and guide patch selection for Hierarchical Trace Contrastive Learning, providing local contrastive supervision across visual layers. RATD combines local context, spatial structure, and original-image details, then compares learned descriptors between appearance-matched regions. Bidirectional comparison messages are integrated with local features for dense localization. The two components share a visual encoder and are jointly trained using only image-level authenticity labels. Experiments on multiple public benchmarks demonstrate that our framework outperforms the evaluated weakly supervised baselines in image manipulation localization.
