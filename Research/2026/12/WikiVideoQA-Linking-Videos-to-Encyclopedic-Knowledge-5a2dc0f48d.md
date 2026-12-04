---
title: "WikiVideoQA: Linking Videos to Encyclopedic Knowledge"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04507"
tags: ["WikiVideoQA", "视频问答", "知识检索"]
---

# WikiVideoQA: Linking Videos to Encyclopedic Knowledge

发布108.5k问答的百科知识视频问答数据集，实验显示检索比模型规模更有效，9B模型可超越大40倍开源模型。

[阅读原文](https://arxiv.org/abs/2612.04507)

## 内容

arXiv:2612.04507v1 Announce Type: cross
Abstract: Many questions about real-world videos cannot be answered from their visual content alone, as they require identifying the specific entity on screen and recalling long-tail knowledge that video language models often lack. For images, this problem is typically addressed by retrieving external documents, assuming that the entity is clearly visible in a single, curated image. In videos, however, the same entity may appear only briefly, under occlusion, or across shifting viewpoints, making the localization of visual evidence about the entity an integral part of the problem. To foster research in this direction, we introduce WikiVideoQA, the first large-scale dataset for knowledge-based video question answering paired with controlled Wikipedia corpora. It contains 108.5k question--answer pairs over 15.5k video--entity pairs, filtered by a human-aligned multimodal judge and grounded in reference Wikipedia pages and supporting passages, together with two nested knowledge bases of 200k and 2M pages. Benchmarking several video language models, we show that retrieval is a more effective lever than scale, and that it enables a 9B model to surpass open models up to 40$\times$ larger. Still, current retrievers leave a large margin with respect to an oracle provided with the reference page, and their effectiveness on visually dynamic videos strongly depends on the selected input frames.
