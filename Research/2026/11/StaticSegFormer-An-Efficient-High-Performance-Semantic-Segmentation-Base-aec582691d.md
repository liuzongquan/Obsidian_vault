---
title: "StaticSegFormer: An Efficient High-Performance Semantic Segmentation Based on Static Structured Pruning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04811"
tags: ["静态剪枝", "语义分割", "帧率提升"]
---

# StaticSegFormer: An Efficient High-Performance Semantic Segmentation Based on Static Structured Pruning

提出面向注意力层的静态结构化剪枝StaticSegFormer，Cityscapes帧率最高提升34%且无mIoU损失。

[阅读原文](https://arxiv.org/abs/2608.04811)

## 内容

arXiv:2608.04811v2 Announce Type: replace
Abstract: Structured pruning enhances the efficiency of deep neural networks (DNNs) by eliminating groups of parameters during inference. Previous methods mostly reduce computational complexity (FLOPs), while semantic segmentation performance (mIoU) slightly drops. Accordingly, recent dynamic structured pruning methods aim at reducing the performance drop, while lowering the FLOPs even more. However, on the ADE20K and Cityscapes benchmarks, our study reveals that on a GPU platform such dynamic methods exhibit a surprisingly low frame rate far below a simple static approach, while having comparable results in mIoU and FLOPs. To address this issue, we propose a static structured pruning method for attention layers, that achieves both, a lower FLOPs and a high frame rate [fps] of the SegFormer network, the latter increased by up to 34% relative on the Cityscapes dataset, while having no mIoU performance drop at all. Our so-called StaticSegFormer method is strongest for small encoders and large images.
