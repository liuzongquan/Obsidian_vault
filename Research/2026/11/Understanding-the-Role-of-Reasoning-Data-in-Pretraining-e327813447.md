---
title: "Understanding the Role of Reasoning Data in Pretraining"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19042"
tags: ["推理数据", "预训练配比", "线性Transformer"]
---

# Understanding the Role of Reasoning Data in Pretraining

构建原子事实与推理轨迹分离的数据设定，推导最优原子信号权重随推理链长增加、随未覆盖事实比例下降。

[阅读原文](https://arxiv.org/abs/2611.19042)

## 内容

arXiv:2611.19042v1 Announce Type: cross
Abstract: Reasoning data expose models to multi-step reasoning, but reasoning traces may cover only a subset of the available facts. How should pretraining balance atomic facts with reasoning traces? We study this question by constructing a setting in which every fact provides an atomic training signal, while only a subset appears in reasoning supervision, enabling us to measure generalization to transitions observed atomically but never used in training traces. For a linear transformer, we derive the weight assigned to atomic training signals that minimizes held-transition squared error and show that its leading-order optimum increases with reasoning-chain length and decreases with the fraction of facts held out from reasoning traces. These trends persist in a full transformer layer with an MLP, softmax attention, and cross-entropy loss. We further validate the role of reasoning complexity and data coverage in two natural-language settings: controlled multi-hop reasoning and mathematical pretraining. Together, our results provide a principled view of how reasoning-chain structure and data coverage should shape the allocation of training data during pretraining.
