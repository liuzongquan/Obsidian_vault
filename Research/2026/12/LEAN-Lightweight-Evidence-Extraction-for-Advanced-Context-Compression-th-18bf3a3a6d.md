---
title: "LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03679"
tags: ["LEAN", "上下文压缩", "RAG"]
---

# LEAN: Lightweight Evidence Extraction for Advanced Context Compression through Goal-aligned Training

提出LEAN轻量目标对齐上下文压缩框架，以强化学习平衡答案质量、压缩率与延迟。

[阅读原文](https://arxiv.org/abs/2612.03679)

## 内容

arXiv:2612.03679v1 Announce Type: cross
Abstract: Effective context compression for Retrieval-Augmented Generation (RAG) requires a careful balance among three competing objectives: preserving evidence for accurate answer generation, achieving substantial context reduction, and minimizing latency introduced by the compression process. However, existing approaches struggle to harmonize these aspects, relying either on heuristic supervision or on large language models (LLMs), which fail to serve sufficient compression and incur considerable latency overhead. In this paper, we introduce LEAN, a lightweight, goal-aligned context compression framework that optimizes this triad of objectives through a tailored reward design and document-level inference. LEAN undergoes supervised warm-up to establish an evidence-aware policy and achieves a favorable balance through goal-aligned reinforcement learning, which employs answer quality and compression rate as a unified feedback signal. Empirical evaluations across various setups show that LEAN consistently achieves competitive RAG performance with high compression rates and extremely low compression latency compared to major baselines. Notably, these benefits become more evident as retrieval depth increases, as it discards a large portion of irrelevant content while maintaining essential cues. Furthermore, evidence-level analyses demonstrate LEAN's capacity to discriminate between supporting evidence and misleading distractors in noise-intensive environments. Our code and model are available at https://github.com/dltmddbs100/LEAN.
