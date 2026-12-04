---
title: "DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05203"
tags: ["DECoR", "代码注释改写", "预训练数据"]
---

# DECoR: Boosting Coding LLMs Through Disciplined and Scalable Code Pre-Training Data Comment Rewriting

用强化学习训练1.5B注释改写器丰富代码预训练数据，产出约52B token，BigCodeBench增益最大。

[阅读原文](https://arxiv.org/abs/2612.05203)

## 内容

arXiv:2612.05203v1 Announce Type: new
Abstract: Code large language models (LLMs) are commonly pre-trained on corpora that include code-related natural language (NL) to strengthen text-code alignment. Code comments provide this alignment signal directly within source files, but large-scale code corpora are often sparsely or poorly commented. We propose Disciplined and Efficient Code Pre-Training Data Rewriting (DECoR), a pipeline for enriching comments in code pre-training data. DECoR constructs rewriting supervision from well-documented code and trains a 1.5B-parameter rewriter with reinforcement learning (RL). The reward combines an LLM judge's assessment of the comments with a penalty for edits to the underlying Python. During RL, the rewriter learns to document parameters and return values in structured comments. Applying DECoR to code pre-training corpora produces approximately 52B tokens of comment-enriched data. In from-scratch experiments with 1B and 30B-A3B models, DECoR yields the largest gains on BigCodeBench. On the Stack, the 1B model outperforms both baselines on BigCodeBench at a fixed token budget and at checkpoints near the first four epoch boundaries. The baselines use either the original data or rewrites from a model trained with supervised fine-tuning. Longer rewrites change how often the model sees each file within a token budget, making it difficult to isolate the effects of comment content, length, and repetition. See our GitHub repository for data and code.
