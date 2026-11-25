---
title: "Concepts in Motion: Temporal Concept Bottleneck Model for Interpretable Video Classification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2509.20899"
tags: ["MoTIF", "概念瓶颈", "可解释视频分类"]
---

# Concepts in Motion: Temporal Concept Bottleneck Model for Interpretable Video Classification

提出MoTIF，用逐概念时序自注意力与VLM类别条件概念发现，实现无人工概念标注的可解释视频分类。

[阅读原文](https://arxiv.org/abs/2509.20899)

## 内容

arXiv:2509.20899v4 Announce Type: replace
Abstract: Concept Bottleneck Models (CBMs) enable interpretable image classification by structuring predictions around human-understandable concepts, but extending this paradigm to video remains challenging due to the difficulty of extracting concepts and modeling them over time. In this paper, we introduce MoTIF (Moving Temporal Interpretable Framework), a transformer-based concept architecture that operates on sequences of temporally grounded concept activations, by employing per-concept temporal self-attention to model when individual concepts recur and how their temporal patterns contribute to predictions. Central to the framework is a class-conditioned VLM-based concept discovery module that extracts object- and action-centric textual concepts from training videos, yielding temporally expressive concept sets without manual concept annotation. Across multiple video benchmarks, this combination improves over global concept bottlenecks and remains competitive within the interpretable concept-bottleneck setting, while narrowing the gap to strong black-box video baselines that we report as contextual references. Code available at github.com/patrick-knab/MoTIF.
