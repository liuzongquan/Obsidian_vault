---
title: "Scaling Point-in-Time Language Models: Enabling Economic Evaluation of Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.11889"
tags: ["时点模型", "金融回测", "数据泄漏"]
---

# Scaling Point-in-Time Language Models: Enabling Economic Evaluation of Embeddings

用时间过滤语料训练月度时点语言模型检查点，4B参数接近Gemma-3-4B等无时间限制模型，支持金融回测。

[阅读原文](https://arxiv.org/abs/2607.11889)

## 内容

arXiv:2607.11889v3 Announce Type: replace-cross
Abstract: Large language models trained on unrestricted internet corpora inevitably embed information from the future, introducing lookahead bias that compromises the validity of backtests and causal inference in finance and the social sciences. Point-in-time language models--trained exclusively on text available up to each calendar date--eliminate this leakage by construction, but existing efforts typically produce models that lag substantially behind their unconstrained counterparts. We show that this performance gap can be substantially narrowed through scale. Training decoder-only transformers with up to 4 billion parameters on 1 trillion chronologically filtered tokens from FineWeb, we construct a sequence of monthly model checkpoints spanning 2013-2024. Across a range of common-sense reasoning and language understanding benchmarks, our models approach the performance of leading open-weight models of comparable size (e.g., Gemma-3-4B and LLaMA-7B) trained on temporally unrestricted data, although a performance gap remains on several tasks. Instruction fine-tuning via LoRA further improves downstream usability. We release the complete pipeline--including dataset construction, training infrastructure, and evaluation code--to enable reproducible point-in-time language modeling and to support research applications that require strict temporal validity.
