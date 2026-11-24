---
title: "Scalar Tuned Lens Summaries Offer Limited Incremental Value for Mid-Generation Abstention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29589"
tags: ["Tuned Lens", "中途拒答", "探针"]
---

# Scalar Tuned Lens Summaries Offer Limited Incremental Value for Mid-Generation Abstention

论文比较Tuned Lens标量特征与中间状态探针，发现标量摘要对生成中途拒答的增量价值有限。

[阅读原文](https://arxiv.org/abs/2611.29589)

## 内容

arXiv:2611.29589v1 Announce Type: new
Abstract: Mid-generation abstention aims to stop an unpromising response before spending its remaining computation budget. Intermediate transformer states may help predict eventual correctness, but whether scalar summaries of their vocabulary predictions add useful evidence is less clear. We compare Tuned Lens entropy and divergence features with final-state and raw intermediate-state probes under matched, causal evaluation. Across eight instruction-tuned models on MATH-500, raw intermediate states improve ranking, whereas scalar-only probes usually trail the final-state baseline. Scalar hybrids have positive exceptions, but their advantage over position-matched permutation controls is small. Cross-fitted residual comparisons further show that gains over a final-state probe need not require aligned scalar features. Actual stopping runs on two model sizes and two benchmarks reveal a separate accuracy--computation trade-off, with token savings overstating wall-time savings for scalar policies. The evidence supports a restricted empirical conclusion about these scalar features, not a general negative claim about intermediate representations.
