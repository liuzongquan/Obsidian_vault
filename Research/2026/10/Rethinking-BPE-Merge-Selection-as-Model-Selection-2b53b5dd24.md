---
title: "Rethinking BPE: Merge Selection as Model Selection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26225"
tags: ["BPE", "分词器", "模型选择"]
---

# Rethinking BPE: Merge Selection as Model Selection

将BPE合并预算选择建模为统计模型选择问题，用信息论准则选取合并集，合成数据可改善低资源分词器。

[阅读原文](https://arxiv.org/abs/2610.26225)

## 内容

arXiv:2610.26225v1 Announce Type: new
Abstract: Subword tokenization methods such as Byte-Pair Encoding (BPE) are a core component of modern language models; yet, tokenizer capacity remains typically determined by a fixed merge budget, chosen heuristically. Since larger vocabularies increase memory usage and computational cost, selecting compact and effective token inventories is essential for efficient language modeling. We study the optimization of a BPE merge budget as a statistical model selection problem and investigate information-theoretic criteria for \emph{computing optimal merge sets} directly from corpus statistics. To further improve the merge selection in limited data conditions, we augment the BPE training corpora with synthetic texts generated from the original data, providing estimates for the unigram and bigram distributions. Experiments across multiple corpora and downstream tasks show that using a principled vocabulary selection technique reduces model size, with little degradation in performance. We further observe that synthetic data can yield better tokenizers, especially in low-resource settings.
