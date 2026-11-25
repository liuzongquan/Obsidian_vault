---
title: "Seek-and-View Reasoning for Multi-View Spatial Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11810"
tags: ["Vantage", "视角规划", "多视角空间推理"]
---

# Seek-and-View Reasoning for Multi-View Spatial Understanding

提出Seek-and-View范式与免训练框架Vantage，六个VLM与六个基准上平均绝对提升8.2%。

[阅读原文](https://arxiv.org/abs/2610.11810)

## 内容

arXiv:2610.11810v2 Announce Type: replace
Abstract: Existing multi-view spatial reasoning remains constrained by sparse and fixed viewpoints. Consequently, vision-language models (VLMs) must infer spatial relations solely from these fixed views, leading to fragile cross-view alignment and a geometry-to-language bottleneck. To overcome these issues, we formulate a novel Seek-and-View reasoning paradigm that seeks a viewpoint to make the queried spatial relation directly observable and interprets the sought view to support the spatial reasoning. Building on this paradigm, we propose Vantage, a training-free and model-agnostic framework that structures VLM reasoning for viewpoint planning and evidence-augmented spatial understanding, with a 3D foundation model supporting view synthesis. Specifically, we develop a viewpoint-grounded reasoning stage that translates spatial queries into targeted viewpoint plans. A subsequent geometry-grounded evidence augmentation stage synthesizes new views and incorporates visual evidence alongside preceding reasoning contexts for final answering. Together, these stages reduce reliance on language-based cross-view alignment. Extensive experiments on six VLMs across six benchmarks show consistent improvements in overall accuracy, with an average absolute gain of 8.2% without fine-tuning.
