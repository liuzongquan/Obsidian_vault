---
title: "Embedding Consistency Regulation for Persistent Semantic Routing in Compact Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.00543"
tags: ["ECR", "语义路由", "嵌入一致性"]
---

# Embedding Consistency Regulation for Persistent Semantic Routing in Compact Language Models

用嵌入一致性正则ECR探测持久语义路由，语言路由准确率99.93%，并提出编码器无关的RRR诊断指标。

[阅读原文](https://arxiv.org/abs/2601.00543)

## 内容

arXiv:2601.00543v2 Announce Type: replace-cross
Abstract: Language models are increasingly deployed under tight memory and compute constraints, where semantic routes (e.g., language, tone, or intent) may be assigned before decoding. However, these routes may not remain reflected in generated responses. We study this phenomenon as \emph{persistent semantic routing}. We investigate this property using Embedding Consistency Regulation (ECR) as a minimal probe. ECR derives a short discrete prefix for each input using a frozen embedding model and applies the same prefix construction during both training and inference. In controlled prefix-assignment experiments, ECR achieves 99.93\% $\pm$ 0.12\% language routing accuracy, while random, shuffled, and dummy controls remain near chance (34--36\%). This gap is not reliably captured by likelihood: some controls achieve competitive NLL despite losing routing consistency. We introduce Response Routing Recoverability (RRR), an encoder-independent diagnostic that tests whether assigned routes remain observable after generation. Routing recoverability persists across multilingual settings, unsupervised partitions, reduced precision, and transfer tasks. These findings establish routing persistence as a distinct and measurable property of language models, complementary to task performance and likelihood.
