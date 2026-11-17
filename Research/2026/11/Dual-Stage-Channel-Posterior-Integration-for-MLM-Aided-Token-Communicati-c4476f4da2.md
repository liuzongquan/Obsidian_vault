---
title: "Dual-Stage Channel-Posterior Integration for MLM-Aided Token Communications"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18958"
tags: ["MLM", "Token通信", "信道后验"]
---

# Dual-Stage Channel-Posterior Integration for MLM-Aided Token Communications

提出接收端双阶段信道后验融合框架，利用MLM在一次推理中重建多个不可靠Token。

[阅读原文](https://arxiv.org/abs/2611.18958)

## 内容

arXiv:2611.18958v1 Announce Type: new
Abstract: Token transmission over conventional digital modulation is vulnerable to channel impairments, leading to bit errors that cause received tokens to become contextually inconsistent. This paper proposes a receiver-side dual-stage channel-posterior integration framework for masked language model (MLM)-aided token reconstruction. In the proposed framework, the receiver detects unreliable token positions from channel reliability and constructs a vocabulary-level channel-posterior. In particular, within the receiver, Posterior-Weighted Input Embedding (PWE) injects this posterior into the MLM input, while Adaptive Output Logit Fusion (AOF) reuses it at the output with a channel-adaptive weight. Consequently, multiple unreliable tokens can be reconstructed in a single bidirectional MLM inference without retransmission, transmitter-side encoding, or additional MLM training. Experiments over noisy channels show up to a $67.2$\% improvement in cosine similarity over context-only MLM reconstruction, with consistent gains across different MLM architectures and existing language-model-aided methods.
