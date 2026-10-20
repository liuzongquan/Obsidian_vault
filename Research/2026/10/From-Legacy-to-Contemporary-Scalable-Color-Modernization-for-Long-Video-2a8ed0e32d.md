---
title: "From Legacy to Contemporary: Scalable Color Modernization for Long Video"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26391"
tags: ["老视频上色", "免训练框架", "SW-IGC"]
---

# From Legacy to Contemporary: Scalable Color Modernization for Long Video

论文提出免训练长视频色彩现代化框架，用文本引导编辑模型处理关键帧再传播镜头级色彩变换，并提出SW-IGC一致性指标。

[阅读原文](https://arxiv.org/abs/2610.26391)

## 内容

arXiv:2610.26391v1 Announce Type: new
Abstract: Bringing legacy video back to contemporary screens does not necessarily make it look contemporary. Earlier imaging pipelines often leave color casts, muted chroma, weak con- trast, and tonal imbalance, while correcting these character- istics still relies heavily on expert colorists and scales poorly to long, multi-shot videos. We formulate long video color modernization, a task that updates the chromatic and tonal appearance of legacy color footage while preserving scene content and coherence across frames and shots. We introduce a scalable, training-free framework that jointly modernizes grids of temporally adjacent keyframes using a pretrained text-guided image editing model, producing coherent con- temporary references without paired supervision. Compact shot-specific color transforms then propagate these adjust- ments throughout each shot, preserving spatial structure and temporal stability. We conduct a multidimensional evaluation on diverse legacy videos spanning five decades. We combine a human evaluation of perceived modernness with quantita- tive measures of content fidelity, temporal stability, percep- tual quality, and efficiency, and introduce Source-Weighted Inter-shot Grade Consistency (SW-IGC) to assess grade co- herence across shots. On our evaluation set, our frame- work achieves the highest perceived modernness while re- maining competitive across complementary measures, open- ing a path toward the systematic study of long video color modernization. Code is available at https://github.com/jiwoomood/ Video\_Color\_Modernization.git
