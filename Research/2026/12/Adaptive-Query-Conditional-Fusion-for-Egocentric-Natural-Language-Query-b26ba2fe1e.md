---
title: "Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03792"
tags: ["NLQ定位", "第一视角视频", "查询条件融合"]
---

# Adaptive Query-Conditional Fusion for Egocentric Natural Language Query Grounding

为自我中心自然语言查询定位引入手部轨迹并按查询内容条件化融合，Ego4D NLQ上整体性能最优。

[阅读原文](https://arxiv.org/abs/2612.03792)

## 内容

arXiv:2612.03792v1 Announce Type: new
Abstract: Egocentric Natural Language Query (NLQ) grounding aims to localize, within a long first-person video, the temporal interval that answers a free-form text query. Not all queries rely on the same visual evidence: a manipulation query is answered by hand kinematics, a social query by appearance, and a localization query by scene context. Existing systems, however, fuse auxiliary modalities uniformly across all query types and ignore the semantic structure that the queries themselves encode. We argue that fusion should instead be conditioned on the query, so that each evidence source contributes only when it is relevant. Building on this principle, we introduce hand trajectory as an auxiliary modality that complements video and text for NLQ grounding, particularly informative for manipulation-centric queries, and a Query-Conditional Fusion module that weights it according to query content. On Ego4D NLQ, our method attains the best overall performance and improves or matches uniform-fusion methods across all query categories.
