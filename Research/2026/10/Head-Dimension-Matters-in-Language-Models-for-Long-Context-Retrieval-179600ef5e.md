---
title: "Head Dimension Matters in Language Models for Long-Context Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32213"
tags: ["注意力头维度", "长上下文检索", "预训练"]
---

# Head Dimension Matters in Language Models for Long-Context Retrieval

在固定参数预算下研究注意力头维度对长上下文检索的影响，发现更宽的头带来更高检索头比例与更好性能。

[阅读原文](https://arxiv.org/abs/2610.32213)

## 内容

arXiv:2610.32213v1 Announce Type: cross
Abstract: Multi-head attention retrieves and combines context representations through query--key interactions and value aggregation, with head dimension constraining the per-head representation space. In long-context processing, it remains unclear whether allocating a fixed parameter budget to fewer, wider heads improves information retrieval. In this paper, we investigate how head dimension affects the performance of long-context retrieval tasks. Our empirical studies reveal that pretraining loss and short-context non-retrieval task performance are not affected much by head dimension, while long-context retrieval performance improves with wider heads at fixed model sizes. We find that models with wider heads have a higher proportion of retrieval heads, associating more parameters with retrieval. Our ablation studies also show that the retrieval performance improves with wider heads even when the projection weights in attention modules are frozen during long-context continual pretraining, suggesting that wider heads not only benefit updates in attention modules but lead to more effective adaptation of components such as embeddings and MLPs.
