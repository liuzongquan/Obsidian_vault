---
title: "Scaling Point-in-Time Language Models: Enabling Economic Evaluation of Embeddings"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.11889"
tags: ["Point-in-Time LM", "前视偏差", "训练检查点"]
---

# Scaling Point-in-Time Language Models: Enabling Economic Evaluation of Embeddings

用1万亿按时间过滤token训练最高40亿参数LLM，构建2013-2024逐月检查点以消除前视偏差并接近同期开放模型。

[阅读原文](https://arxiv.org/abs/2607.11889)

## 内容

arXiv:2607.11889v3 Announce Type: replace-cross
Abstract: Large language models trained on unrestricted internet corpora inevitably embed information from the future, introducing lookahead bias that compromises the validity of backtests and causal inference in finance and the social sciences. Point-in-time language models--trained exclusively on text available up to each calendar date--eliminate this leakage by construction, but existing efforts typically produce models that lag substantially behind their unconstrained counterparts. We show that this performance gap can be substantially narrowed through scale. Training decoder-only transformers with up to 4 billion parameters on 1 trillion chronologically filtered tokens from FineWeb, we construct a sequence of monthly model checkpoints spanning 2013-2024. Across a range of common-sense reasoning and language understanding benchmarks, our models approach the performance of leading open-weight models of comparable size (e.g., Gemma-3-4B and LLaMA-7B) trained on temporally unrestricted data, although a performance gap remains on several tasks. Instruction fine-tuning via LoRA further improves downstream usability. We release the complete pipeline--including dataset construction, training infrastructure, and evaluation code--to enable reproducible point-in-time language modeling and to support research applications that require strict temporal validity.
