---
title: "A2Mamba: Attention-augmented State Space Models for Visual Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2507.16624"
tags: ["A2Mamba", "Mamba混合架构", "ImageNet 86.1%"]
---

# A2Mamba: Attention-augmented State Space Models for Visual Recognition

提出A2Mamba，用多尺度注意力增强状态空间模型的跨注意力聚合，ImageNet-1K达86.1% top-1。

[阅读原文](https://arxiv.org/abs/2507.16624)

## 内容

arXiv:2507.16624v2 Announce Type: replace
Abstract: Transformers and Mamba, initially invented for natural language processing, have inspired backbone architectures for visual recognition. Recent studies integrated Local Attention Transformers with Mamba to capture both local details and global contexts. Despite competitive performance, these methods are limited to simple stacking of Transformer and Mamba layers without any interaction mechanism between them. Thus, deep integration between Transformer and Mamba layers remains an open problem. We address this problem by proposing A2Mamba, a powerful Transformer-Mamba hybrid network architecture, featuring a new token mixer termed Multi-scale Attention-augmented State Space Model (MASS), where multi-scale attention maps are integrated into an attention-augmented SSM (A2SSM). A key step of A2SSM performs a variant of cross-attention by spatially aggregating the SSM's hidden states using the multi-scale attention maps, which enhances spatial dependencies pertaining to a two-dimensional space while improving the dynamic modeling capabilities of SSMs. Our A2Mamba outperforms all previous ConvNet-, Transformer-, and Mamba-based architectures in visual recognition tasks. For instance, A2Mamba-L achieves an impressive 86.1% top-1 accuracy on ImageNet-1K. In semantic segmentation, A2Mamba-B exceeds CAFormer-S36 by 2.5% in mIoU, while exhibiting higher efficiency. In object detection and instance segmentation with Cascade Mask R-CNN, A2Mamba-S surpasses MambaVision-B by 1.2%/0.9% in AP^b/AP^m, while having 40% fewer parameters. Code is publicly available at https://github.com/LMMMEng/A2Mamba.
