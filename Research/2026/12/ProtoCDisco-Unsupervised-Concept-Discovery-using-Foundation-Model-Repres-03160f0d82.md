---
title: "ProtoCDisco: Unsupervised Concept Discovery using Foundation Model Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02829"
tags: ["ProtoCDisco", "概念发现", "基础模型表征"]
---

# ProtoCDisco: Unsupervised Concept Discovery using Foundation Model Representations

论文提出ProtoCDisco，从基础模型表征中无监督学习原型锚点以发现空间一致、互不重叠的视觉概念，75人评测显示语义一致性更优。

[阅读原文](https://arxiv.org/abs/2612.02829)

## 内容

arXiv:2612.02829v1 Announce Type: new
Abstract: Visual concept discovery aims to identify recurring visual patterns in data, providing a structured vocabulary for describing visual content. However, in learned representations, concepts are not explicitly defined: they remain hidden within high-dimensional features, without clear structure. Existing approaches attempt to uncover such concepts through post-hoc discovery methods, supervised prototype-based models, or clustering-based approaches, but typically struggle to simultaneously achieve spatial precision, unsupervised discovery, and semantic consistency across images. We propose ProtoCDisco, a framework that discovers visual concepts from foundation model representations without supervision. Our method learns a set of prototype anchors in a structured feature space, yielding precise concepts that are spatially coherent (consistently localized across images), distinct (minimally overlapping), and complete (preserving the backbone's discriminative power). Across diverse datasets and backbones, our concepts achieve competitive classification-probing performance while substantially improving coherence and distinctness. A 75-participant study evaluating 2,000 concepts on CUB-200 finds significantly higher ratings for semantic consistency, spatial focus, and interpretability for ProtoCDisco, with greater inter-rater agreement than baselines.
