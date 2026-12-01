---
title: "OSEF: One-Step Evidence Fusion for Cross-Video Scene Procedure Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.29401"
tags: ["OSEF", "跨视频规划", "证据融合"]
---

# OSEF: One-Step Evidence Fusion for Cross-Video Scene Procedure Planning

提出跨视频场景过程规划任务及OSEF证据融合方法，在NIV、CrossTask和COIN上无需重训提升联合成功率2.40至6.79个百分点。

[阅读原文](https://arxiv.org/abs/2607.29401)

## 内容

arXiv:2607.29401v3 Announce Type: replace
Abstract: Procedure planning in instructional videos predicts actions between supplied start and goal observations (video scene procedure planning, or VSPP, in our notation). We introduce Cross-Video Scene Procedure Planning (CVSPP), which instead takes a start--goal query and candidate videos, and predicts an action sequence together with its supporting video and interval. Two challenges arise: demonstrations of the same task can support different transitions, and an early retrieval error can deprive the planner of relevant evidence. We construct a dedicated benchmark from eleven video sources, with task-specific queries, candidate sets, and linked video--interval--plan references. Its fourteen settings support a broad study of nine adapted planner families. We propose One-Step Evidence Fusion (OSEF), which retains candidate features while producing interval-conditioned planning representations. Separate boundary scores model the supporting interval, and compatible-mass decoding combines the probability of the same complete plan across overlapping intervals before selecting the output. Joint evaluation requires video, interval, and plan to match one reference example. Across four matched development-data comparisons on NIV, CrossTask, and COIN, compatible-mass decoding increases mean joint success by $2.40$--$6.79$ percentage points without retraining. On NIV, query-only controls retain plan accuracy yet sharply reduce joint success; donor-interface studies examine how VSPP models use retrieved visual states. We further identify temporal-reference sensitivity: changing only the reference projection can reverse the decoding gain, exposing an evaluation challenge for the new task.
