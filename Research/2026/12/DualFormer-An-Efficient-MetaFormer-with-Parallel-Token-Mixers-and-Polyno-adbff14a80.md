---
title: "DualFormer: An Efficient MetaFormer with Parallel Token Mixers and Polynomial Kernel Mixing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40857"
tags: ["DualFormer", "MetaFormer", "多项式核"]
---

# DualFormer: An Efficient MetaFormer with Parallel Token Mixers and Polynomial Kernel Mixing

提出DualFormer，在MetaFormer中并行卷积与多项式核Token Mixer，ImageNet上兼顾精度与效率。

[阅读原文](https://arxiv.org/abs/2611.40857)

## 内容

arXiv:2611.40857v1 Announce Type: new
Abstract: Image classification models benefit from capturing local features and global context. While MetaFormer based architectures have achieved strong performance, most rely on a single Token Mixer, which may limit representation diversity and the ability to model complementary feature interactions efficiently. In this paper, we introduce a Polynomial Kernel-based Token Mixer for modeling nonlinear feature interactions within the MetaFormer framework. To utilize this nonlinear modeling capability while maintaining computational efficiency, we propose a dual-path Token Mixer architecture. One branch employs Separable Convolutions to efficiently capture local patterns, while the other uses the proposed Polynomial Kernel Mixer in shallow stages and attention mechanisms in deeper stages to model feature interactions and global context. This design enables complementary feature extraction with limited computational overhead. Experiments on ImageNet-1K demonstrated that the proposed architecture achieves a competitive accuracy-efficiency trade-off across multiple model scales. The results suggest that combining nonlinear correlation modeling with efficient local feature extraction provides an effective and practical design strategy for MetaFormer-based image classification models.
