---
title: "CELESTE: Grounding Concept-Based Explanations in What the Classifier Sees"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03950"
tags: ["CELESTE", "概念解释", "视觉token"]
---

# CELESTE: Grounding Concept-Based Explanations in What the Classifier Sees

提出CELESTE将概念发现、命名、定位为视觉token，使分类预测可追溯到图像区域。

[阅读原文](https://arxiv.org/abs/2612.03950)

## 内容

arXiv:2612.03950v1 Announce Type: cross
Abstract: Concept-based models explain image classifiers in human-understandable terms, but most of them reduce each concept to a scalar score computed from the whole image, so the classifier never sees the visual evidence behind it. To address this, we introduce CELESTE, a concept-based classifier in which each concept is discovered, named, localized at the pixel level, and passed to the classifier as a visual token, with no concept annotations, predefined vocabulary, or fine-tuning of foundation models. A frozen vision-language model names the concepts in an image, a text-promptable segmenter grounds them, and each is encoded as a spotlight token that keeps its local context. A lightweight Transformer classifies from these tokens, so each prediction is traced to named image regions. On five scene, food, and multi-label benchmarks, CELESTE outperforms a concept bottleneck model built on the same concepts and approaches a black-box CLIP classifier. In a user study, participants recovered the model's prediction from its concepts alone in 80% of cases (chance 25%) and agreed with its attention ranking in 83% of comparisons (chance 50%).
