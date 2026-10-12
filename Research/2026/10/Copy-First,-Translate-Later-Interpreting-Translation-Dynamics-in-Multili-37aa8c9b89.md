---
title: "Copy First, Translate Later: Interpreting Translation Dynamics in Multilingual Pretraining"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.17633"
tags: ["多语言预训练", "翻译机制", "1.7B模型"]
---

# Copy First, Translate Later: Interpreting Translation Dynamics in Multilingual Pretraining

用1.7B多语言模型的细粒度检查点追踪翻译能力发展，发现先复制后泛化的两阶段模式。

[阅读原文](https://arxiv.org/abs/2604.17633)

## 内容

arXiv:2604.17633v3 Announce Type: replace
Abstract: Large language models exhibit impressive cross-lingual capabilities. However, prior work analyzes this phenomenon through isolated factors and at sparse points during training, limiting our understanding of how cross-lingual generalization emerges--particularly in the early phases of learning. To study the early trajectory of linguistic and translation capabilities, we pretrain a multilingual 1.7B model on nine diverse languages, capturing checkpoints at a much finer granularity. We use word-level translation as a testbed, introducing a novel dataset to trace how translation develops over training through behavioral analyses, model-component analysis, and parameter-based ablations. We find that the model quickly acquires basic linguistic capabilities in parallel with token-level copying, while translation develops in two distinct phases: an initial phase dominated by copying and surface-level similarities, and a second phase in which more generalizing translation mechanisms are developed while copying is refined. Together, these findings provide a fine-grained view of how cross-lingual generalization develops during multilingual pretraining.
