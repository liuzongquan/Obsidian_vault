---
title: "Let the Gate Decide: Per-Lookup Precision for Quantized Conditional Memory in LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35985"
tags: ["GateRQ", "条件记忆", "量化"]
---

# Let the Gate Decide: Per-Lookup Precision for Quantized Conditional Memory in LLMs

GateRQ按门控值分配条件记忆查找精度，在DeepSeek-V4.1-Flash上将GPU表内存降低7.8倍。

[阅读原文](https://arxiv.org/abs/2610.35985)

## 内容

arXiv:2610.35985v1 Announce Type: cross
Abstract: Conditional memory layers, such as DeepSeek's Engram, attach large hashed n-gram tables to a language model, and removing them from DeepSeek-V4.1-Flash costs 36.8 PopQA points. Low-bit quantization loses long-tail facts first, and the standard remedy, giving more bits to frequently accessed rows, backfires: refining lookups by access frequency is worse than refining them at random. We trace this to the gate that scales each retrieved row. A lookup's quantization error is weighted by its gate, which is small for frequent n-grams, large for the rare n-grams of long-tail entities, and computable from a 1-bit code. GateRQ therefore stores each row as a ladder of 1-bit residual codes, keeps level 1 in GPU memory to compute the gate, and reads deeper levels only for the lookups the gate ranks highest. Without retraining, GateRQ cuts GPU table memory by 7.8x on DeepSeek-V4.1-Flash, which raises vLLM throughput by 11%-31% over FP8 tables, while losing about 1 PopQA point at 1.50 bits read per lookup and 0.2 points at 2.10 bits across two models.
