---
title: "OCCA-Seg: Object and Channel Context Aggregation for Semantic Segmentation of Remote Sensing Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30267"
tags: ["OCCA-Seg", "遥感分割", "上下文聚合"]
---

# OCCA-Seg: Object and Channel Context Aggregation for Semantic Segmentation of Remote Sensing Images

OCCA-Seg聚合对象与通道上下文增强遥感语义分割，在LoveDA、UAVid等数据集上竞争性提升。

[阅读原文](https://arxiv.org/abs/2611.30267)

## 内容

arXiv:2611.30267v1 Announce Type: new
Abstract: Semantic segmentation, which assigns a class label to each pixel, is a key task in computer vision. However, semantic segmentation of remote sensing images (RSIs) remains challenging because of complex scenes and objects at multiple scales, which limits segmentation accuracy. To address these challenges, we propose a context aggregation scheme called object and channel context aggregation (OCCA), consisting of three components: object contextual attention module (OCAM), channel contextual attention module (CCAM), and aggregation module (AM). Firstly, motivated by the observation that each pixel shares the class label of the object to which it belongs, object-level context represents each pixel through aggregating context from its corresponding object class. Secondly, because feature channels are correlated with object categories, channel-wise context models channel-wise contextual dependencies conditioned on object categories. Finally, the context information from OCAM and CCAM are fed into AM and used to weight and modulate the object context, enhancing the discriminative ability of the segmentation model. The experiments on several public remote sensing datasets including LoveDA, UAVid, ISPRS Potsdam, and Vaihingen datasets demonstrate competitive improvements over existing methods.
