---
title: "MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37442"
tags: ["MemTab", "记忆分块", "LoCoMo"]
---

# MemTab: An Efficient Memory Chunking and Indexing Method Based on Position-Space Combinatorial Optimization

提出MemTab，按语义分割长时记忆并为每块生成检索线索且不改写原文，用1.54亿参数双指针网络免LLM调用完成，LoCoMo与LongMemEval上领先。

[阅读原文](https://arxiv.org/abs/2611.37442)

## 内容

arXiv:2611.37442v1 Announce Type: new
Abstract: Long-term memory lets autonomous agents sustain coherent interactions across extended horizons, yet most existing methods cut the stream at a fixed token threshold and then rewrite the chunks into summaries, graphs, or trees. In practice, fixed cuts ignore where topics actually shift in unstructured memory text, and rewriting irreversibly discards original content. To address both, we introduce Memory Tabs, which segments a long memory by semantics, pairs each chunk with a concise retrieval cue, and leaves the source text unmodified. Then, we formulate its construction as a combinatorial optimization problem, and propose MemTab, a 154M dual-pointer network that chunks a memory and builds an index for each chunk without any LLM call. On LoCoMo and LongMemEval-S, MemTab reaches 73.83% and 84.20% QA accuracy and 90.71% and 96.39% Recall@10, outperforming other memory baselines. The MemTab model weights are available on https://github.com/ZJU-LLMs/MemTab.
