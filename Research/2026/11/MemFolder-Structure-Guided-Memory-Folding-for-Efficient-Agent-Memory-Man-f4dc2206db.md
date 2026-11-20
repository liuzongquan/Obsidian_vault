---
title: "MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26427"
tags: ["MemFolder", "Agent记忆", "记录折叠"]
---

# MemFolder: Structure-Guided Memory Folding for Efficient Agent Memory Management

以结构引导折叠历史记录与上下文长度，在Mem0上减少50%记录仍保留99%平均性能。

[阅读原文](https://arxiv.org/abs/2611.26427)

## 内容

arXiv:2611.26427v1 Announce Type: new
Abstract: Long-term agents accumulate large external memory stores as interactions unfold, increasing the costs of storage, retrieval, and response generation. Efficiency is constrained by two coupled factors: a growing record count increases retrieval overhead, while longer retrieved contexts increase prefill computation and decoding-time attention costs. Existing methods prune or consolidate records, but pruning can discard useful evidence, whereas consolidation may produce fewer yet longer retrieval units. We introduce MemFolder, a structure-guided memory folding framework that sequentially reduces record count and context length. The framework comprises two core components that share memory groups, using cross-record structure to guide both evidence consolidation and compact representation. RecordFolder grounds entity mentions, progressively selects representative yet complementary anchors, and combines semantic and entity affinity with temporal chaining to consolidate compatible records into fewer retrieval units. ContextFolder encodes the original records within these groups into compact text and uses verification feedback to revise encodings when key facts cannot be recovered. Experiments on the three text-based memory benchmarks LoCoMo, PersonaMem, and LongMemEval and the two multimodal benchmarks M3-Bench-web and M3-Bench-robot demonstrate the strong performance of our methods. Notably, on Mem0, RecordFolder retains 99.0% of the original average performance across the three text-based benchmarks with 50% fewer records, exceeding the strongest baseline by 1.9 percentage points in performance retention. Combined with ContextFolder, existing record compression methods further shorten their output records while retaining most of their performance.
