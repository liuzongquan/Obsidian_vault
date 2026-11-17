---
title: "How Far Is Too Far? Object Recognition Declines Monotonically with Semantic Distance"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19747"
tags: ["语义距离", "物体识别", "背景上下文"]
---

# How Far Is Too Far? Object Recognition Declines Monotonically with Semantic Distance

构建ImageNet-OOC1k控制物体与背景语义距离，发现35个视觉模型识别精度随距离单调下降。

[阅读原文](https://arxiv.org/abs/2611.19747)

## 内容

arXiv:2611.19747v1 Announce Type: new
Abstract: Vision models are sensitive to object-background context, yet it remains unclear how recognition changes as the semantic distance between objects and backgrounds increases. We introduce ImageNet-OOC1k, a benchmark enabling graded control of object-background relationships along a continuous consensus visual-semantic dissimilarity axis. This formulation reveals a highly consistent monotonic decline in recognition accuracy across 35 models spanning convolutional neural networks, Vision Transformers, and vision-language models. Internal analyses of Vision Transformers reveal patterns consistent with aggregation failure, where object evidence is present at the patch level but not consolidated into the final prediction. Using this characterization as a diagnostic probe, a simple spatial re-ranking strategy recovers a subset of these errors and improves in-sample accuracy by up to 5.7 percentage points. These results establish context sensitivity as a continuous and predictable property of modern vision systems, with Vision Transformer analyses suggesting that aggregation limitations may contribute to some failure types even when object evidence remains available.
