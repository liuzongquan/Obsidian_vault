---
title: "Efficient Wide-Beam Generative Retrieval with Model-Native Trie Decoding and Shared-Context Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22309"
tags: ["生成式检索", "Trie解码", "SGLang"]
---

# Efficient Wide-Beam Generative Retrieval with Model-Native Trie Decoding and Shared-Context Attention

论文提出Trie-Head与共享上下文注意力，宽波束生成式检索闭环吞吐提升最高5.57倍。

[阅读原文](https://arxiv.org/abs/2611.22309)

## 内容

arXiv:2611.22309v1 Announce Type: new
Abstract: Generative retrieval (GR) predicts catalog entries as short semantic identifiers (SIDs). Trie-constrained beam search keeps these identifiers valid, but wide beams expose two serving costs: vocabulary-wide score tensors that are mostly discarded, and repeated attention over the same prompt. We present Trie-Head, a model-native output interface that stores the identifier trie as validated GPU tensors. Compared with a Python custom logit processor (CLP), it reduces CPU--GPU coordination and memory traffic by avoiding Python constraint callbacks and vocabulary-wide candidate buffers. It scores compact codebook candidates and streams the full-vocabulary normalizer, preserving the original model's valid-token scores in real arithmetic without retraining. Shared-context attention complements this output path by reusing prompt key/value blocks across beams while preserving their private decode tails. We implement both mechanisms in SGLang and evaluate candidate sourcing for LinkedIn Hiring Assistant and qualification retrieval for the Qualification Retrieval Platform. The combined system improves closed-loop throughput by up to 5.57x over the CLP baseline and up to 2.63x over BF16 FlashRec at a common beam width of 200 on the Qualification Retrieval Platform workload.
