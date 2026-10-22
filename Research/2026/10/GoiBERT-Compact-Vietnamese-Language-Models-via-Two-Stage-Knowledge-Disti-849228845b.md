---
title: "GoiBERT: Compact Vietnamese Language Models via Two-Stage Knowledge Distillation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30067"
tags: ["GoiBERT", "越南语", "知识蒸馏"]
---

# GoiBERT: Compact Vietnamese Language Models via Two-Stage Knowledge Distillation

提出GoiBERT两个紧凑越南语编码器，用两阶段知识蒸馏在八项基准上取得高效表现。

[阅读原文](https://arxiv.org/abs/2610.30067)

## 内容

arXiv:2610.30067v1 Announce Type: new
Abstract: Vietnamese pre-trained encoders have improved rapidly, but the strongest ones are large, multilingual-vocabulary models or depend on external word segmentation, which makes them costly to deploy. We present GoiBERT, a family of two compact Vietnamese encoders with 26M and 49M parameters that operate directly on raw text. GoiBERT learns from two complementary teachers. A same-tokenizer Vietnamese encoder first teaches general-purpose representations. A much larger teacher then provides task-level guidance through soft labels that are generated without ever labeling its own training data. Across eight benchmarks covering text classification, aspect-based sentiment analysis, natural language inference, and named entity recognition, GoiBERT-large achieves the highest average score among non-teacher models. It does so with fewer than half the parameters of the strongest compact baseline and twice its throughput. GoiBERT-base retains 99% of that baseline's performance at a quarter of its size. Our analysis shows that compression is nearly lossless for sentiment and classification tasks but remains costly for inference and entity recognition, which points to clear directions for future work. Our code and models are available at: https://github.com/Nhantran65/GoiBERT.git
