---
title: "TASTE: Time-Aware Sequential Evidence Selection with Adaptive Stopping for Time-Sensitive Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35454"
tags: ["TASTE", "时序问答", "证据选择"]
---

# TASTE: Time-Aware Sequential Evidence Selection with Adaptive Stopping for Time-Sensitive Question Answering

论文提出TASTE时序证据选择方法，联合学习选哪些证据与何时停止，在等量证据下充分率更高、时间冲突率更低。

[阅读原文](https://arxiv.org/abs/2611.35454)

## 内容

arXiv:2611.35454v1 Announce Type: new
Abstract: Time-sensitive question answering needs evidence that supports a complete answer under temporal constraints. Temporally relevant candidates may repeat the same information while missing other answer parts, and fixed top-k selection cannot adapt to evidence sufficiency. We propose TASTE (Time-Aware Sequential Evidence Selection), which jointly learns what evidence to select next and when to stop. Its policy uses semantic and temporal features together with the selected evidence to favor complementary support, stop when support is sufficient, or return an empty set when no supporting evidence is available. Supervised warm-start and reinforcement learning encourage sufficient, temporally matched, compact evidence sets. Experiments on two fixed-pool datasets show higher sufficiency and useful rates than ranking baselines at matched evidence counts, lower temporal conflict rates, and cross-dataset transfer. TASTE returns empty sets for 80.9% of unanswerable test questions in TempPool-TimeQA.
