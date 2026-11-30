---
title: "Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37486"
tags: ["时序知识图谱", "状态空间模型", "外推"]
---

# Multi-Scale Selective State-Space Memory for Temporal Knowledge Graph Extrapolation

提出多尺度选择性状态空间记忆MS3M用于时序知识图谱外推，六个基准Hits@1全领先，新实体MRR最高提升32.1%。

[阅读原文](https://arxiv.org/abs/2611.37486)

## 内容

arXiv:2611.37486v1 Announce Type: new
Abstract: Temporal knowledge graph (TKG) extrapolation forecasts future facts from strictly causal histories, where predictive cues span conflicting timescales: acute recent triggers, durable long-range regimes, and repeated subject-relation habits. Existing methods typically flatten history into a single temporal resolution and aggregate or copy past events passively, diluting immediate shifts with stale noise, truncating long-range regularities, or degrading sharply on novel entities. We propose MS3M (Multi-Scale Selective State-Space Memory), which reframes TKG extrapolation as multi-resolution selective memory consolidation paired with recurrence-calibrated open-space forecasting. MS3M first constructs a causal multi-scale pyramid via parameter-free, mask-aware coarsening to separate event-level triggers from coarse behavioral trajectories. Within each scale, an input-dependent diagonal selective state-space recurrence governs memory retention, writing, and readout exposure in strictly linear $O(dL)$ time, avoiding nonlinear RNN hidden-state coupling. Finally, query-conditioned attention retrieves multi-scale memory for full-entity generation, softly calibrated by a frequency- and recency-aware recurrence branch via a supervised adaptive gate. Across six benchmarks, MS3M leads Hits@1 on all six datasets and MRR on five (up to +6.53 Hits@1 on WIKI, +5.67 MRR on YAGO), with up to +32.1% relative MRR gains on novel entities.
