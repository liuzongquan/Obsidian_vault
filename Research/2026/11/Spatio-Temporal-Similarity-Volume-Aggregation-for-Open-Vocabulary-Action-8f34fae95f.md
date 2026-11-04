---
title: "Spatio-Temporal Similarity Volume Aggregation for Open-Vocabulary Action Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.23288"
tags: ["SimVA", "开放词表", "动作识别"]
---

# Spatio-Temporal Similarity Volume Aggregation for Open-Vocabulary Action Recognition

提出相似度体聚合框架SimVA，保留patch级视觉-文本对应提升开放词表动作识别。

[阅读原文](https://arxiv.org/abs/2605.23288)

## 内容

arXiv:2605.23288v2 Announce Type: replace
Abstract: Recent Open-Vocabulary Action Recognition (OVAR) methods typically aggregate visual features into a global representation before computing text alignment, a process that obscures local patch information and fine-grained spatio-temporal cues. We propose Similarity Volume Aggregation (SimVA), a framework that constructs a dense 4D spatio-temporal similarity volume from patch-level visual-text similarities. SimVA constructs a spatio-temporal similarity volume over local video tokens and action classes, and employs class sampling to ensure similarity aggregation scalable to large vocabularies. The similarity volume is refined by spatial aggregation, which contextualizes local similarity patterns to improve intra-frame consistency. Motion-aware modulation further injects inter-frame variation cues, highlighting dynamically changing regions. Mamba-based temporal aggregation then models the evolution of class-conditioned similarity patterns across frames. By maintaining dense visual-text correspondence, SimVA effectively transfers CLIP to video action recognition, achieving competitive performance across zero-shot, few-shot, and base-to-novel benchmarks.
