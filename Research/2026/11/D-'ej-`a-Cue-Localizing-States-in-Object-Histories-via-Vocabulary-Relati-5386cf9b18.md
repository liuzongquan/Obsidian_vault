---
title: "D\\'ej\\`a Cue: Localizing States in Object Histories via Vocabulary-Relative Coordinates"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.02044"
tags: ["Déjà Cue", "物体状态检索", "MS-VOST"]
---

# D\'ej\`a Cue: Localizing States in Object Histories via Vocabulary-Relative Coordinates

提出免训练框架，用词表相对坐标定位物体历史中的状态时刻，并构建MS-VOST数据集，Top-1时序IoU提升0.42至1.14个百分点。

[阅读原文](https://arxiv.org/abs/2608.02044)

## 内容

arXiv:2608.02044v2 Announce Type: replace
Abstract: Object tracking preserves identity through visual changes, but cannot tell when an object is whole, cut, or peeled. We study state-moment retrieval: locating when a tracked object exhibits each state in a supplied set of descriptions. However, absolute image--text similarity can favor shared object semantics, obscuring the distinctions needed to localize individual states. Our insight is that the alternatives themselves provide a reference for measuring state evidence. We introduce D\'ej\`a Cue, a training-free framework that centers description embeddings on a state-balanced vocabulary mean, producing query directions that compare each state against its alternatives. Using frozen vision--language encoders, D\'ej\`a Cue calibrates frame scores and retrieves intervals at multiple durations within contiguous visible runs. We construct MS-VOST by annotating 620 object histories with 2,465 states. With the encoder and temporal search fixed, D\'ej\`a Cue improves all three localization metrics over absolute scoring across eight encoder configurations, raising Top-1 temporal IoU by 0.42--1.14 percentage points. These gains persist across four text constructions, and candidate-ranking analysis shows that the vocabulary reference brings relevant intervals forward within the same search space. These results establish the supplied state vocabulary as an object-specific reference for localizing semantic states from frozen visual representations.
