---
title: "Reconsolidatable Streaming 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36099"
tags: ["LingBot-Map", "流式重建", "重巩固"]
---

# Reconsolidatable Streaming 3D Reconstruction

LingBot-Map 2.0加入几何上下文重巩固，可在流式与双向注意力间切换，纠正漂移并提升多数据集重建。

[阅读原文](https://arxiv.org/abs/2611.36099)

## 内容

arXiv:2611.36099v1 Announce Type: new
Abstract: In this work, we enhance LingBot-Map with a reconsolidation mechanism, yielding LingBot-Map 2.0. Underlying this design is the observation that popular streaming reconstruction systems process each frame in a single pass, which often causes errors to accumulate over time. Instead, we adopt a hierarchical strategy in which the lower layers inherit the streaming capability of LingBot-Map, while the upper layers can switch between a streaming mode and a reconsolidation mode. The two modes share identical weights and differ only in the use of causal versus bidirectional attention. As a result, reconsolidation can be triggered at any time step, upon which the upper layers jointly re-process all selected keyframes and update the KV cache with the refined results, ensuring that subsequent streaming steps always benefit from the most up-to-date context. This capability, termed Geometric Context Reconsolidation (GCR), makes drift correction a native part of the model design, obviating the need for offline refinement. Alongside GCR, we also strengthen the base model of LingBot-Map 2.0, which outperforms existing streaming reconstruction counterparts across nine settings on seven datasets. Notably, our proposed feed-forward reconsolidation alone, without iterative optimization or an external back-end, suffices to lift LingBot-Map 2.0 above loop-closure-equipped streaming methods and offline models on most benchmarks.
