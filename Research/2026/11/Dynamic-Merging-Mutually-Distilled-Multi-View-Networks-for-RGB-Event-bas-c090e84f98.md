---
title: "Dynamic Merging Mutually-Distilled Multi-View Networks for RGB-Event-based Representation Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00107"
tags: ["RGB-Event", "互蒸馏", "多模态融合"]
---

# Dynamic Merging Mutually-Distilled Multi-View Networks for RGB-Event-based Representation Learning

提出多视图互蒸馏与动态合并，融合RGB与事件相机表征，提升多模态事件数据集性能。

[阅读原文](https://arxiv.org/abs/2611.00107)

## 内容

arXiv:2611.00107v2 Announce Type: replace
Abstract: Multi-modal fusion algorithms combining conventional frame-based cameras and event cameras have recently attracted substantial research attention. Typically, existing approaches convert event streams into frames, voxels, or tensors, and then learn the required spatiotemporal information from these transformed event representations for fusion with conventional frame-camera data. Obviously, such paradigms only exploit the limited representational capacity of event data. Moreover, standard training pipelines fail to fully leverage diverse model parameters obtained throughout the learning process. In this paper, we propose a novel mutual distillation method leveraging multi-view teacher network weights to better integrate multiple event representations and achieve model-parameter level fusion. Specifically, we employ multiple encoders to extract different types of event representations and perform mutual knowledge distillation at both the feature-level and logit-level in this process. Afterwards, we perform a dynamic hierarchical model merge strategy on the model parameters from the first stage to yield a unified multi-modal RGB-Event representation model. Experimental results across multiple event-based datasets demonstrate that our proposed framework achieves significant performance improvements.
