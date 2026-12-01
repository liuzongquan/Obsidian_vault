---
title: "Jolia 2: Reconciling Vision-Language Alignment and Dense Visual Learning for 3D CT Foundation Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38128"
tags: ["Jolia 2", "CT基础模型", "MaTIS"]
---

# Jolia 2: Reconciling Vision-Language Alignment and Dense Visual Learning for 3D CT Foundation Models

提出MaTIS训练方法引入器官掩码的空间信号，Jolia 2在约30个CT模型中分类排名第一，权重将开源。

[阅读原文](https://arxiv.org/abs/2611.38128)

## 内容

arXiv:2611.38128v1 Announce Type: new
Abstract: A foundation model should serve many tasks with one encoder. In CT, finding classification and segmentation are the two most common tasks, yet no model leads on both. Image-text alignment learns global representations adapted for classification, but leaves spatial features weakly structured. Image-only self-supervision and segmentation training give well-structured spatial features, but lag behind on classification. We argue that this trade-off comes from a missing spatial signal in report alignment, and that organ masks can supply it. We introduce Jolia 2, a foundation model trained with a novel method, MaTIS (Masks, Text and Image Self-supervision), which adds organ masks to report alignment and image-only self-supervision. It builds on ConQuer, which aligns organ queries with the matching sections of the report and was used to train the first version of Jolia. The masks now guide where each organ query looks and train the spatial features through a segmentation head. Masks come from an automatic segmentation model, with no human annotation, and are used as training targets, not at inference, unlike most mask-based methods. On five backbones, this improves both tasks by 1.8 AUC on finding classification, and 3.0 Dice for segmentation on average over ConQuer. A coarse signal, like a point or a box per organ keeps most of the gain. Jolia 2, trained with MaTIS on public data, ranks first among about 30 CT models on finding classification (mean AUC 88.9 vs. 85.9), and leads zero-shot classification and retrieval. Additionally, Jolia 2 helps to bridge the gap between finding classification and segmentation: with a frozen encoder, it is ahead of all self-supervised and vision-language models, only behind a supervised segmentation model. These results show that one frozen encoder can serve both tasks, once report alignment receives a spatial signal. Weights will be released shortly.
