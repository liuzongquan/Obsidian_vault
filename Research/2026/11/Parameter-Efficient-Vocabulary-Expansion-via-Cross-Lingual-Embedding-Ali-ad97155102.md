---
title: "Parameter-Efficient Vocabulary Expansion via Cross-Lingual Embedding Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30123"
tags: ["MATE", "词表扩展", "跨语言对齐"]
---

# Parameter-Efficient Vocabulary Expansion via Cross-Lingual Embedding Alignment

提出MATE跨语言嵌入对齐词表扩展方法，每词元新增参数减少8倍并提升分词压缩。

[阅读原文](https://arxiv.org/abs/2611.30123)

## 内容

arXiv:2611.30123v1 Announce Type: new
Abstract: Continual pretraining with vocabulary expansion is often used to make large language models (LLMs) more effective and efficient at handling new languages. However, when LLMs are extended to many languages simultaneously, the number of model parameters increases significantly. In addition, the newly added tokens do not receive the same number of training steps as the tokens in the original vocabulary, which sometimes causes vocabulary expansion to yield only limited performance improvements. We propose leveraging the semantic equivalence between words in the model's primary language and those in the extended vocabulary to transfer learned representations. In this paper, we introduce MATE, a parameter-efficient vocabulary expansion method that enables effective cross-lingual transfer with 8 times fewer additional parameters per token. MATE reduces the average tokenization compression ratio and delivers improvements on multiple benchmarks.
