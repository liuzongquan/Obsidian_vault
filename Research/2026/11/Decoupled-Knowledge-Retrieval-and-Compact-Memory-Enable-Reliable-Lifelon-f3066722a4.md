---
title: "Decoupled Knowledge Retrieval and Compact Memory Enable Reliable Lifelong Model Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25861"
tags: ["BiSpace", "终身编辑", "存储压缩"]
---

# Decoupled Knowledge Retrieval and Compact Memory Enable Reliable Lifelong Model Editing

提出BiSpace解耦检索与知识注入空间，单条编辑存储降至10.2%并支持16K次编辑。

[阅读原文](https://arxiv.org/abs/2611.25861)

## 内容

arXiv:2611.25861v1 Announce Type: new
Abstract: Lifelong model editing requires continuously incorporating new facts into deployed large language models (LLMs) without expensive retraining or compromising existing capabilities. Memory-based editors offer an appealing solution by keeping the base parameters untouched, yet their practical use is hindered by linearly growing storage requirements and deteriorating retrieval performance as edits accumulate. To tackle these problems, we introduce BiSpace, a lifelong model editing framework that decouples memory retrieval from knowledge injection across two distinct representation spaces. BiSpace routes queries and identifies relevant edits in an external semantic space, while injecting the corresponding knowledge into the internal representation space of the LLM through sparse and storage-efficient updates. Extensive experiments show that BiSpace shrinks each entry's storage to only about 10.2% of the original and shows strong resilience to long edit sequences of up to 16K edits. On a more challenging benchmark, BiSpace further improves Overall Performance by more than 23% over existing methods. These results advance memory-based editing toward reliable long-term model maintenance at scale.
