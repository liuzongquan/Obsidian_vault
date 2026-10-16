---
title: "JEPA-DNA: Grounding Genomic Foundation Models through Joint-Embedding Predictive Architectures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.17162"
tags: ["JEPA-DNA", "基因组基础模型", "联合嵌入预测"]
---

# JEPA-DNA: Grounding Genomic Foundation Models through Joint-Embedding Predictive Architectures

提出JEPA-DNA，将联合嵌入预测架构融入生成式训练，在17个基因组任务提升线性探针与零样本性能。

[阅读原文](https://arxiv.org/abs/2602.17162)

## 内容

arXiv:2602.17162v4 Announce Type: replace
Abstract: Genomic Foundation Models (GFMs) typically rely on Masked Language Modeling (MLM) or Next-Token Prediction (NTP) to learn the "Laws of Nature". While effective at capturing local syntax, these generative paradigms prioritize token-level reconstruction over high-level functional context. We introduce JEPA-DNA, a model-agnostic continual training framework that integrates a Joint-Embedding Predictive Architecture (JEPA) with traditional generative objectives. By supervising global sequence embeddings in a latent space, JEPA-DNA forces models to predict the functional representations of masked genomic segments, shifting the learning signal from token recovery to semantic alignment. We evaluate JEPA-DNA on 17 diverse genomic benchmark tasks, demonstrating consistent gains in linear probing and zero-shot performance regardless of the underlying GFM architecture or generative objective, and establishing a new state-of-the-art for GFMs under the linear-probing protocol. Through extensive ablation studies, we further characterize the synergistic interplay between generative and latent objectives. Our code is provided in the supplementary material.
