---
title: "MGE-PO: Entropy-Aware Credit Assignment for Mathematical Reasoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23245"
tags: ["MGE-PO", "熵感知", "信用分配"]
---

# MGE-PO: Entropy-Aware Credit Assignment for Mathematical Reasoning

论文提出MGE-PO四象限优势塑形，Qwen3-8B-Base六基准macro avg@32提升3.23-3.69%。

[阅读原文](https://arxiv.org/abs/2610.23245)

## 内容

arXiv:2610.23245v1 Announce Type: new
Abstract: GRPO assigns the same group-relative advantage to equally rewarded responses within a question, leaving their generation uncertainty unused. We introduce MGE-PO, centered on four-quadrant (4Q) advantage shaping that combines verified correctness with rollout generation entropy. Correctness determines the sign of an additional correction, while entropy controls its magnitude: lower-entropy successes receive larger bonuses and higher-entropy failures receive larger penalties. An online entropy-based question curriculum supports this credit rule using cached rollout measurements. At the final checkpoint after eight training epochs on Qwen3-8B-Base, adding 4Q across three policy optimization settings yields absolute gains of 3.23-3.69% in six-benchmark macro avg@32 and 4.24-11.06% in macro pass@32. On Qwen2.5-7B-Base, the complete configuration raises four-benchmark macro avg@32 from 41.5% to 45.4%.
