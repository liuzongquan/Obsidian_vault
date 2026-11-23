---
title: "Towards Text-Mask Consistency in Medical Image Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27050"
tags: ["医学分割", "文本掩码一致性", "双向注意力"]
---

# Towards Text-Mask Consistency in Medical Image Segmentation

提出C2Seg两阶段框架改善文本-掩码一致性，在四个公开医学影像数据集提升分割精度。

[阅读原文](https://arxiv.org/abs/2611.27050)

## 内容

arXiv:2611.27050v1 Announce Type: new
Abstract: Vision-language models for medical image segmentation often produce masks that conflict with the accompanying text, especially under multi-site/multi-lesion descriptions. We trace this failure to two factors: (i) highly templated and repetitive clinical language causes one-to-one hard contrastive learning to yield numerous false negatives, weakening cross-modal alignment; and (ii) predominantly vision-driven, one-way cross-attention lacks a language-dominant, spatially aware pathway, hindering effective injection of textual semantics into the spatial visual domain. To this end, we propose Consistency-enhanced Two-stage Segmentation (C2Seg). In the pretraining stage, Cluster-aware Contrastive Learning uses a frozen strong baseline to construct an intra-batch text similarity matrix as soft labels, thereby alleviating false negative conflicts and producing more discriminative visual representations. In the fusion stage, we introduce a Bidirectional Complementary Attention Module, where each modality dominates attention along its own path, fostering deep interaction and structural consistency between visual and textual representations. In order to enhance the expressive power of multimodal features, we further adopt KAN-based Attention Gating. Without updating the language encoder, our approach significantly improves text-mask consistency and segmentation accuracy on four public medical imaging datasets. The source code is available at https://github.com/JGuiidev/C2Seg.
