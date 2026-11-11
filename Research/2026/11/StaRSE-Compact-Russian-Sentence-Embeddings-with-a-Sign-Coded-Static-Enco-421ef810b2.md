---
title: "StaRSE: Compact Russian Sentence Embeddings with a Sign-Coded Static Encoder"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14236"
tags: ["StaRSE", "俄语句向量", "静态编码器"]
---

# StaRSE: Compact Russian Sentence Embeddings with a Sign-Coded Static Encoder

提出StaRSE俄语静态句向量编码器，符号位存储词向量，CPU每句0.08毫秒，超静态基线7.98分。

[阅读原文](https://arxiv.org/abs/2611.14236)

## 内容

arXiv:2611.14236v1 Announce Type: new
Abstract: Transformer sentence encoders provide strong retrieval quality, but their inference cost becomes a bottleneck when embeddings must be produced on CPUs or refreshed frequently. We introduce StaRSE, a compact Russian static sentence encoder that removes Transformer inference at deployment time: token directions are stored as sign bits, token norms are stored separately, and sentences are encoded by mean pooling over norm-scaled sign directions. StaRSE is initialized from ruBERT-base, fine-tuned on Russian adjacent-sentence and task-shaped pairs, and post-trained with a contrastive stage that directly optimizes the sign-projected token table. On RuMTEB, StaRSE reaches a task mean of $51.16$, $7.98$ points above the strongest included static baseline. The packaged model occupies $11.3$ MiB and has a mean CPU latency of $0.08$ ms per sentence, compared with an estimated $55.7$ MiB 16-bit parameter footprint and $1.43$ ms mean CPU latency for the closest-quality contextual encoder. Ablations examine adjacent-sentence supervision, token norms, and direct sign-projected post-training.
