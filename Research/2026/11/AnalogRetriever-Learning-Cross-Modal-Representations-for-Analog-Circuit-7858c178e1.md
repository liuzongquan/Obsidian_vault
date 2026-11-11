---
title: "AnalogRetriever: Learning Cross-Modal Representations for Analog Circuit Retrieval"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.23195"
tags: ["模拟电路", "跨模态检索", "RAG"]
---

# AnalogRetriever: Learning Cross-Modal Representations for Analog Circuit Retrieval

提出三模态模拟电路检索框架，将Masala-CHAI网表编译率提至99.97%，Recall@1达75.2%。

[阅读原文](https://arxiv.org/abs/2604.23195)

## 内容

arXiv:2604.23195v2 Announce Type: replace-cross
Abstract: Analog circuit design relies heavily on reusing existing intellectual property (IP), yet searching across heterogeneous representations such as SPICE netlists, schematics, and functional descriptions remains challenging. Existing methods are largely limited to exact matching within a single modality, failing to capture cross-modal semantic relationships. To bridge this gap, we present AnalogRetriever, a unified tri-modal retrieval framework for analog circuit search. We first build a high-quality dataset on top of Masala-CHAI through a two-stage repair pipeline that raises the netlist compile rate from 22.0\% to 99.97\%. Built on this foundation, AnalogRetriever encodes schematics and descriptions with a vision-language model and netlists with a port-aware relational graph convolutional network, mapping all three modalities into a shared embedding space via curriculum contrastive learning. Experiments show that AnalogRetriever achieves an average Recall@1 of 75.2\% across all six cross-modal retrieval directions, significantly outperforming existing baselines. When integrated into the AnalogCoder agentic framework as a retrieval-augmented generation module, it consistently improves functional pass rates and enables previously unsolved tasks to be completed.
