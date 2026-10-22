---
title: "DualView: Adaptive Local-Global Fusion for Multi-Hop Document Reranking"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.18767"
tags: ["DualView", "多跳检索", "重排序"]
---

# DualView: Adaptive Local-Global Fusion for Multi-Hop Document Reranking

提出双视角级联重排框架DualView，MuSiQue上Top-4召回99.4%、延迟4毫秒。

[阅读原文](https://arxiv.org/abs/2605.18767)

## 内容

arXiv:2605.18767v2 Announce Type: replace-cross
Abstract: Multi-hop question answering requires aggregating information from multiple documents, a critical capability for knowledge-intensive applications. A fundamental challenge lies in efficiently identifying the minimal relevant document set from retrieved candidates while maintaining high recall.
We present an efficient dual-view cascaded reranking framework for multi-hop document reranking. Operating as a lightweight post-retrieval stage over E5-base-v2 candidates, our architecture comprises: (1) a Local Scorer employing stacked cross-attention for fine-grained query-document relevance; and (2) a Global Scorer modeling inter-document dependencies via Transformer-based context aggregation. These views are dynamically fused through an Adaptive Gate conditioned on query semantics.
Under the fixed candidate set reranking setting with offline cached embeddings, our model achieves competitive results, particularly outstanding on MuSiQue with 99.4% Top-4 Recall and 97.8% Full Hit accuracy at 4.0 ms latency (249 QPS). It substantially outperforms 600M-parameter cross-encoders (BGE-Large: 92.0% Recall, Jina-v3: 90.1% Recall) while maintaining 5 to 6 times lower latency. Ablation studies validate that both Local and Global views contribute substantially to multi-hop performance.
