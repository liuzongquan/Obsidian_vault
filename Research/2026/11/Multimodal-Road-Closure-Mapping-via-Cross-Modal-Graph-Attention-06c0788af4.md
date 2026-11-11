---
title: "Multimodal Road Closure Mapping via Cross-Modal Graph Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13192"
tags: ["道路封闭", "跨模态图注意力", "路网"]
---

# Multimodal Road Closure Mapping via Cross-Modal Graph Attention

用多模态多任务框架联合做道路封闭分类与路段关联，封闭分类准确率72.7%，超前沿VLM 28个百分点。

[阅读原文](https://arxiv.org/abs/2611.13192)

## 内容

arXiv:2611.13192v1 Announce Type: cross
Abstract: Accurate and timely identification of road closures is critical for large-scale navigation and logistics systems, yet remains challenging due to the need to jointly reason over visual evidence, spatial context, and road network topology. Existing approaches either rely on manual map updates or focus on detecting closure-related objects without resolving which road segment is affected. In this work, we introduce a unified multimodal and multitask framework that jointly performs road closure classification (no, partial, complete) and road segment association within a single learning architecture. Our model integrates graph-structured map data, satellite imagery augmented with projected street-level detections, and street-view images using modality-specific encoders and cross-modal transformer attention, enabling explicit reasoning over visual cues and network topology. Evaluated on nearly 20K real-world scenarios collected from a large-scale commercial vehicle fleet, our approach achieves 72.7% closure classification accuracy and 60% road segment association accuracy, outperforming frontier vision-language models by over 28 percentage points on closure classification while being over 4,000x smaller and 100x faster at inference. Extensive ablations demonstrate the importance of cross-modal attention, edge-aware pooling, and graph message passing for accurate geospatial reasoning. This work establishes the first benchmark for joint road closure classification and segment-level attribution, and shows that task-specific architectural inductive biases substantially outperform general-purpose multimodal models for structured geospatial understanding.
