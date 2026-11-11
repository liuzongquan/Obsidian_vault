---
title: "CroCoMAE: Cross-modal self-supervised collaborative representation learning for SAR-optical remote sensing data"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14124"
tags: ["CroCoMAE", "SAR-光学", "自监督"]
---

# CroCoMAE: Cross-modal self-supervised collaborative representation learning for SAR-optical remote sensing data

提出CroCoMAE，在SAR-光学遥感上联合对比学习与掩码建模，提升场景分类与分割。

[阅读原文](https://arxiv.org/abs/2611.14124)

## 内容

arXiv:2611.14124v1 Announce Type: new
Abstract: Remote sensing increasingly captures the Earth's surface through complementary sensors such as SAR and optical, yet ground-truth annotations remain scarce, limiting supervised approaches. Self-supervised learning (SSL) addresses the label scarcity, and cross-modal SSL further exploits the complementarity between co-located sensors, but existing cross-modal frameworks align modalities mostly through global image-level representations or treat them as largely redundant, leaving their fine-grained complementary structure underexploited. We propose CroCoMAE, a cross-modal SSL framework for SAR-optical remote sensing that unifies contrastive learning and masked image modeling within a ViT-based architecture, operating at two complementary levels. At the image level, an intra-modality contrastive loss on the class token yields globally discriminative, augmentation-invariant representations. At the patch level, masked image modeling drives fine-grained per-modality representations, while a cross-modal contrastive objective aligns a shared subspace across SAR and optical patch tokens, leaving the complementary subspace unconstrained to retain modality-specific information. On two SAR-optical benchmarks covering scene classification and semantic segmentation, CroCoMAE improves over uni-modal SSL baselines and outperforms state-of-the-art cross-modal frameworks in most configurations, with gains in both single-modality and multi-modal evaluation across varying label regimes and the largest improvements on semantic segmentation.
