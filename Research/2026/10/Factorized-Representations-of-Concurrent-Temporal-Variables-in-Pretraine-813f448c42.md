---
title: "Factorized Representations of Concurrent Temporal Variables in Pretrained Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.40328"
tags: ["时间变量", "表征分解", "Qwen3"]
---

# Factorized Representations of Concurrent Temporal Variables in Pretrained Language Models

用独立定时的语言切换与话题变化文档，发现预训练语言模型可线性解码两个并发时间变量，并可通过质心平面选择性削弱。

[阅读原文](https://arxiv.org/abs/2610.40328)

## 内容

arXiv:2610.40328v1 Announce Type: cross
Abstract: Language models often need to maintain multiple contextual variables that evolve independently within a document. Prior work has identified structured representations of individual temporal or contextual quantities, but their joint organization remains less understood. We study this question using controlled documents with independently phased language-switch and topic-change timers. Across ten pretrained checkpoints, both timers are linearly decodable from the same hidden states. Removing a timer-associated centroid plane substantially reduces access to its associated variable while having little effect on the concurrent timer, although the planes are nonorthogonal and contain cross-timer information. Separate timer contributions also explain most reproducible variation among joint-state centroids. These signatures persist from 3 to 51 timer values and across Qwen3 checkpoints from 0.6B to 14B. Schedule position affects continuation probabilities, but the tested centroid displacement produces no consistent timer-specific output effect. Together, these results support approximate factorization based on selective accessibility and approximately additive joint-state geometry in overlapping subspaces.
