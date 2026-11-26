---
title: "Learning from Natural Images Untangles Number Sense"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33615"
tags: ["数感", "视觉预训练", "表征几何"]
---

# Learning from Natural Images Untangles Number Sense

用几何框架追踪数量与比例表征变化，发现自然图像预训练增大两子空间夹角，使冲突情境下的读数更稳健。

[阅读原文](https://arxiv.org/abs/2611.33615)

## 内容

arXiv:2611.33615v1 Announce Type: new
Abstract: Numerical cognition is a simple yet fundamental ability that remains challenging for modern vision-language models. Meanwhile, number sense is already present in numerically na\"ive animals, suggesting that it can emerge without explicit numerical learning. Deep neural networks provide a related observation, with numerosity-selective units appearing after training on unrelated natural-image tasks and even before any training. However, these findings leave unresolved whether visual learning contributes beyond the spontaneous emergence of numerical selectivity. Human development provides a clue, as children become better at making judgments in which numerosity and proportion conflict. Here, we introduce a geometric framework to trace how representations of these two quantities change across learning. Although untrained and pretrained networks exhibited similar unit-level numerosity selectivity and basic comparison performance, natural-image pretraining increased the angle between numerosity and proportion subspaces while reducing their overlap, supporting more robust readout under conflict. Direct manipulation of these geometric properties further demonstrated their functional contributions to decoding accuracy and functional independence. Importantly, conventional supervised pretraining was not essential for quantity separation, which also emerged through self-supervised learning without category labels and synthetic-image training without natural-image exposure. Together, our findings suggest that structured visual learning can refine spontaneously emerging number sense into robust and functionally independent quantity representations without explicit numerical training.
