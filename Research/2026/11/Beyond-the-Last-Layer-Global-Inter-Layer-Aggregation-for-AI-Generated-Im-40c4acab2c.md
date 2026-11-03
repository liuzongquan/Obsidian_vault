---
title: "Beyond the Last Layer: Global Inter-Layer Aggregation for AI-Generated Image Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00017"
tags: ["AI图像检测", "层间聚合", "跨数据集泛化"]
---

# Beyond the Last Layer: Global Inter-Layer Aggregation for AI-Generated Image Detection

提出GILA聚合预训练编码器多层全局表示检测AI生成图像，改善跨数据集泛化。

[阅读原文](https://arxiv.org/abs/2611.00017)

## 内容

arXiv:2611.00017v1 Announce Type: cross
Abstract: The rapid development of generative models has made AI-generated images increasingly close to real images. It has also brought several challenges to detectors, including rapid generator updates, large changes in data distribution, and limited cross-dataset generalization. Many existing methods based on pretrained vision encoders primarily use the global representation from the last layer, potentially leaving useful information from intermediate layers underexplored. To address this issue, we propose Global Inter-Layer Aggregation (GILA). GILA extracts global representations from different depths of a frozen encoder, models interactions among layer representations through inter-layer self-attention, and adaptively aggregates the resulting contextualized representations. The method is not tied to a single pretraining objective and does not require fine-tuning the pretrained encoder. We evaluated GILA on three vision backbones with different pretraining objectives, ten seen generators, and three external datasets. The experimental results show that GILA makes better use of multi-layer information in pretrained encoders and improves detection performance and cross-dataset generalization.
