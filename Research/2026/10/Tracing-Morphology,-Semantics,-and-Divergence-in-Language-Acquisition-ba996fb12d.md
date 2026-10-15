---
title: "Tracing Morphology, Semantics, and Divergence in Language Acquisition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19041"
tags: ["语言习得", "形态结构", "Pythia"]
---

# Tracing Morphology, Semantics, and Divergence in Language Acquisition

用Pythia与OLMo中间检查点追踪语言习得过程，发现模型在语义嵌入稳定前就已习得形态结构。

[阅读原文](https://arxiv.org/abs/2610.19041)

## 内容

arXiv:2610.19041v1 Announce Type: cross
Abstract: Understanding the dynamics of language acquisition in Large Language Models (LLMs) is crucial for uncovering how statistical representations evolve into structured linguistic capabilities. However, most existing studies focus primarily on fully trained models, leaving the developmental trajectory across intermediate training stages largely underexplored. In this work, we leverage intermediate checkpoints from open-source models (e.g., Pythia and OLMo) under teacher-forcing evaluation to systematically investigate language acquisition across training steps and model scales. We focus on four core characteristics: morphological structure acquisition, embedding drift, repetition dominance, and co-occurrence effects. Our findings reveal that models acquire morphological structures well before semantic embeddings stabilize. Furthermore, we show that training dataset size has a positive impact on divergence recognition, while co-occurrence during pre-training and repetition during inference have a negative impact on divergence recognition and associative link generation.
