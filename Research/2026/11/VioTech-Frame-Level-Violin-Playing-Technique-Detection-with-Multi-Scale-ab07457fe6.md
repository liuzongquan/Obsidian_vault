---
title: "VioTech: Frame-Level Violin Playing Technique Detection with Multi-Scale Mixture-of-Experts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02680"
tags: ["VioTech", "小提琴技法", "多尺度MoE"]
---

# VioTech: Frame-Level Violin Playing Technique Detection with Multi-Scale Mixture-of-Experts

VioTech在10ms帧级直接检测小提琴演奏技法，并发布首个手工标注数据集VioTech120。

[阅读原文](https://arxiv.org/abs/2611.02680)

## 内容

arXiv:2611.02680v1 Announce Type: cross
Abstract: Playing technique is crucial for expressive violin performance, yet few violin technique detection models exist. Current systems mainly rely on note-level pipelines that first estimate note boundaries and then classify techniques. This is especially problematic for bowed string instruments such as the violin, where soft onsets and continuous bow-string interaction render note segmentation unreliable. Here, we propose VioTech, a frame-level violin technique detection framework that predicts techniques directly at 10 ms resolution without explicit note segmentation. To handle the large temporal-scale variation among techniques, VioTech combines a frozen MERT encoder with a multi-scale Mixture-of-Experts (MoE) architecture and task-specific routing for tonal, articulation, and legato-related predictions. We also introduce VioTech120, the first manually annotated dataset of violin playing techniques constructed from real solo performance recordings, as well as an accompanying note-labeling user interface. Results demonstrate that VioTech achieved consistent improvements over prior methods and significantly enhanced cross-dataset generalization, establishing a new state-of-the-art in violin technique-aware transcription.
