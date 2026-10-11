---
title: "Adapting English Quality Classifiers for Multilingual LLM Pretraining Data Selection"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 76
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11585"
tags: ["质量分类器", "多语言预训练", "数据选择"]
---

# Adapting English Quality Classifiers for Multilingual LLM Pretraining Data Selection

提出把英文质量分类器经机器翻译标签适配到100余种语言，1B-8B规模实验保持下游基准表现。

[阅读原文](https://arxiv.org/abs/2610.11585)

## 内容

arXiv:2610.11585v1 Announce Type: cross
Abstract: Recent advances in large language model (LLM) pretraining highlight the role of high-quality training data in improving performance. While model-based filtering has proven effective in selecting high-quality subsets from web-scale corpora, especially for high-resource languages, low-resource languages face challenges due to limited availability of annotated data. This work explores extending quality filtering to over 100 languages by proposing a multilingual adaptation approach that converts an existing English quality classifier into a multilingual variant. Our approach proposes training a small multi-layer perceptron on top of Transformer encoder-only model embeddings, using multilingual text as input and scores obtained from English classifiers applied to machine-translated text as labels. Our 1B, 3B and 8B scale experiments show that our approach maintains the downstream LLM benchmark performance of existing multilingual model-based filtering baselines, without harming regional and cultural knowledge benchmarks. To further evaluate cross-lingual generalization, we compare classifier scores of high-quality synthetic data and web samples, and the correlation of classifier scores with LLM-based ones, revealing that the classifier can learn the scoring criteria of its original English variant, even for languages not included in its training data.
