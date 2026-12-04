---
title: "Data Diversity Matters: How Varied Data Mixtures Lead to Robust Pretrained Language Models for Luxembourgish"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04461"
tags: ["卢森堡语", "数据多样性", "LUNI"]
---

# Data Diversity Matters: How Varied Data Mixtures Lead to Robust Pretrained Language Models for Luxembourgish

分析不同预训练数据混合对卢森堡语编码器的影响，发现变体数据提升鲁棒性并发布LUNI。

[阅读原文](https://arxiv.org/abs/2612.04461)

## 内容

arXiv:2612.04461v1 Announce Type: new
Abstract: In Natural Language Processing, linguistic variation is frequently treated as noise to be normalised rather than an inherent characteristic of language. This risks collapsing diversity rather than representing it. To instead intentionally include variation in model pretraining, we explore standard-variety alignment within a single language. Using Luxembourgish as a case study, we examine data including the orthographic standard and the non-standard variety. We pretrain encoder models varying in size and data mixture, and compare tokenisers trained on different mixtures. We analyse word-level alignment in the embedding space and evaluate models on different downstream tasks (standard and non-standard). Our main contribution is the first fine-grained analysis of several pretraining data strategies for Luxembourgish encoders with different amounts of variation. We find that diversity through training on non-parallel data leads to a more aligned embedding space, and that training the tokeniser on data with more variation leads to improved robustness and performance. Finally, we present LUNI, a new Luxembourgish encoder that is more robust to occurring variation than existing Luxembourgish encoders.
