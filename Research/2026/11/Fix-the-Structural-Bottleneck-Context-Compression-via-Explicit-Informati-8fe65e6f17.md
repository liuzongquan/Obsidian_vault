---
title: "Fix the Structural Bottleneck: Context Compression via Explicit Information Transmission"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.03784"
tags: ["ComprExIT", "上下文压缩", "最优传输"]
---

# Fix the Structural Bottleneck: Context Compression via Explicit Information Transmission

论文提出基于显式信息传输的上下文压缩框架ComprExIT，跨层选取特征并用全局协调传输计划分配信息，12个数据集上平均F1最多提升18.5%、压缩速度超基线2倍。

[阅读原文](https://arxiv.org/abs/2602.03784)

## 内容

arXiv:2602.03784v5 Announce Type: replace
Abstract: Long-context LLM agents often struggle with growing token, memory, and latency costs, making efficient context compression essential for practical deployment. Existing LLM-as-a-compressor methods remain noticeably inferior to using the full context. We find that this gap partly stems from their inability to preserve contextual information effectively. In this work, we revisit context compression from a structural perspective and identify two key bottlenecks in standard LLM-based compressors: limited coordination among compression tokens during information aggregation, and layerwise dilution that weakens useful signals from intermediate hidden states. To address these limitations, we propose ComprExIT, a new context compression framework based on explicit information transmission. ComprExIT adaptively selects features across frozen LLM layers, then allocates information from anchors to compression slots through a globally coordinated transport plan. Experiments on 12 datasets show that ComprExIT consistently outperforms strong soft-compression baselines, improving average F1 by up to 18.5%, while adding only ~1% trainable parameters and achieving more than 2x faster compression than the fastest baselines. The code will be released upon acceptance.
