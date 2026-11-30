---
title: "Dual-Confidence Contrastive Decoding for Retrieval-Augmented Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.00570"
tags: ["DCCD", "RAG", "对比解码"]
---

# Dual-Confidence Contrastive Decoding for Retrieval-Augmented Generation

针对多文档RAG内部证据冲突提出DCCD，融合文档级与词元级置信度的免训练解码方法。

[阅读原文](https://arxiv.org/abs/2607.00570)

## 内容

arXiv:2607.00570v2 Announce Type: replace
Abstract: Retrieval-augmented generation (RAG) often requires models to answer questions from multiple retrieved documents, where only some sources are relevant and the retrieved bundle may contain stale, noisy, or conflicting evidence. Existing contrastive decoding methods primarily focus on resolving conflicts between the model's internal memory and the retrieved context. In contrast, we study the complementary problem of intra-context conflict in multi-document RAG. To evaluate this setting, we introduce DRQA, a factual-conflict question answering benchmark derived from enterprise deep-research scenarios, where answers are grounded in synthetic enterprise-specific facts that are designed not to be recoverable from the model's internal memory. We further propose Dual-Confidence Contrastive Decoding (DCCD), a training-free decoding method that combines document-level confidence, which estimates whether a document appears sufficient for answering the question, with token-level confidence, which estimates whether that document supports a confident next-token prediction. Across DRQA and standard multi-document QA benchmarks, DCCD achieves the best average performance among full-context and contrastive decoding baselines, with the largest gains on DRQA. These results highlight the importance of source-aware, confidence-gated decoding when retrieved evidence is internally conflicting.
