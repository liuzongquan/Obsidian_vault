---
title: "GeoSCORE: Geometry-Aware Scoring for Structured Visual Prediction in Large Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02022"
tags: ["GeoSCORE", "几何评分", "多模态大模型"]
---

# GeoSCORE: Geometry-Aware Scoring for Structured Visual Prediction in Large Multimodal Models

提出几何感知评分目标GeoSCORE，缓解多模态大模型结构化视觉预测中的几何无关性与序列化敏感。

[阅读原文](https://arxiv.org/abs/2612.02022)

## 内容

arXiv:2612.02022v1 Announce Type: new
Abstract: Structured visual prediction in Large Multimodal Models (LMMs) is increasingly formulated as autoregressive token generation. While this formulation provides a unified interface for visual learning tasks, exact-token supervision does not explicitly distinguish geometrically similar predictions from distant errors. Moreover, different token sequences may describe the same visual structure, although their likelihood losses differ. This paper presents a new Geometry-aware Scoring (GeoSCORE) approach to structured visual prediction in LMMs. In particular, we first characterize two limitations of sequence cross-entropy in LMMs: (1) geometric indifference at fixed target likelihood and (2) sensitivity to equivalent serializations under the geometric loss $d(g(s),g(s^\*))$, where $g$ decodes sequences into visual structures and $d$ measures their geometric discrepancy. To address these limitations, we introduce a GeoSCORE objective that matches the mean geometric representation of decoded predictions to that of the annotation. Our theoretical analysis establishes representation invariance, an excess-score identity characterizing agreement in expected task-loss profiles, and a geometric tolerance bound for metric losses. Additionally, we derive an unbiased autoregressive gradient estimator to optimize our GeoSCORE without differentiating through discrete decoding. Our experiments on visual grounding, referring object pointing, and keypoint localization benchmarks have shown the State-of-the-Art (SOTA) performance of our approach.
