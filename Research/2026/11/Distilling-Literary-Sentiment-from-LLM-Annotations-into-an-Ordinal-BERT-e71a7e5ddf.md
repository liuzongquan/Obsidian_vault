---
title: "Distilling Literary Sentiment from LLM Annotations into an Ordinal BERT Model"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02985"
tags: ["文学情感", "BERT", "序数回归"]
---

# Distilling Literary Sentiment from LLM Annotations into an Ordinal BERT Model

用Gemma 4标注10889句文学文本蒸馏到BERT，BERT-large的Kendallτ达0.589接近教师。

[阅读原文](https://arxiv.org/abs/2611.02985)

## 内容

arXiv:2611.02985v1 Announce Type: new
Abstract: The scarcity of human-annotated literary corpora limits the development of domain-specific sentiment analysis models. This study investigates whether LLM-generated annotations can supervise smaller models for literary sentiment analysis. We fine-tune five BERT models using ordinal regression on 10,889 literary sentences annotated by Gemma 4 31B on a ten-point sentiment scale. The models are evaluated against 1,923 human-annotated sentences from Hemingway's "The Old Man and the Sea", alongside the teacher model and conventional baselines.
BERT-large achieves a Kendall's $\tau$ of 0.589, approaching the teacher's 0.604. Although a constant-neutral predictor achieves the lowest overall mean absolute error (MAE), BERT-base outperforms the teacher on non-neutral sentences, achieving an MAE of 0.726 versus 1.116. These findings demonstrate the potential of LLM-generated supervision for developing smaller literary sentiment models, while highlighting the limitations of aggregate error metrics on predominantly neutral datasets.
