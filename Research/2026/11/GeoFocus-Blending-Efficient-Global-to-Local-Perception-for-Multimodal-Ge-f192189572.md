---
title: "GeoFocus: Blending Efficient Global-to-Local Perception for Multimodal Geometry Problem-Solving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.08524"
tags: ["GeoFocus", "几何解题", "Qwen3-VL"]
---

# GeoFocus: Blending Efficient Global-to-Local Perception for Multimodal Geometry Problem-Solving

提出全局到局部的几何感知训练框架GeoFocus，Qwen3-VL-2B/4B在三个几何解题基准上平均提升5.2/4.9个百分点。

[阅读原文](https://arxiv.org/abs/2602.08524)

## 内容

arXiv:2602.08524v2 Announce Type: replace
Abstract: Geometry problem-solving (GPS) remains challenging for large multimodal models, partly due to limitations in geometric perception. Existing perception-oriented approaches face two key limitations: code-based diagram reconstruction relies on verbose training targets, while perception question-answering supervision may overlook local geometric relations critical to reasoning. To address these limitations, we propose GeoFocus, a global-to-local perception training framework with two complementary components. VertexLang provides compact supervision of global diagram topology through vertex coordinates and connectivity, reducing annotation length by 88% and training time by 20% compared with code-based reconstruction. The Critical Local Perceptor generates targeted question-answer supervision across 13 categories of reasoning-relevant local geometric relations. On three GPS benchmarks, GeoFocus improves Qwen3-VL-2B/4B over matched GRPO-only baselines by 5.2/4.9 percentage points on average, without external tools or additional inference steps. A human evaluation of 200 problems further shows that GeoFocus reduces cases with geometric perception errors from 118 to 80. These results highlight perception-focused training as an effective complement to reasoning optimization for multimodal geometric problem-solving.
