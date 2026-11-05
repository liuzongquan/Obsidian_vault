---
title: "From Waste to Discovery: Recycling High-Scored Unexposed Candidates in Taobao Feed Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05997"
tags: ["URED", "淘宝推荐", "冷启发现"]
---

# From Waste to Discovery: Recycling High-Scored Unexposed Candidates in Taobao Feed Recommendation

论文介绍淘宝召回阶段URED系统，复用高分未曝光候选，发现类目提升3.47%。

[阅读原文](https://arxiv.org/abs/2611.05997)

## 内容

arXiv:2611.05997v1 Announce Type: new
Abstract: Helping users discover new interests is vital to the long-term health of industrial recommender systems, yet the usual remedy, boosting exposure of under-explored (discovery) content, often backfires in production. We report URED (Unexposed Recycling for Efficient Discovery), a training-free recall-stage system serving Taobao feed recommendation at Alibaba for over six months to tens of millions of daily active users. It rests on a production-validated insight: naive boosting fails because it injects cold, information-poor candidates that rankers systematically over-estimate, buying no discovery gain while risking engagement. Items scored highly but never exposed (signals industrial pipelines routinely discard) form a pool that is both relevant and reliably predictable. Over a 30-day horizon URED aggregates them and re-injects at recall time through a lightweight pipeline spanning offline storage, distributed aggregation, and low-latency online serving, adding under 1% latency via a single O(1) lookup per request with no model retraining. Online A/B tests show +3.47% discovered categories and +8.47% content richness with engagement preserved: completion video views rise significantly (+2.62%) and total views move positive (+0.36%, not significant). Ablations confirm both design pillars are necessary: a one-day window collapses the discovery gain to +0.55% (not significant), and random injection without score filtering yields no gain while trending negative on engagement (-0.17%). Across production recall channels, URED reaches 13.9x the platform-average discovery rate (6.3x the strongest nearline baseline) at engagement quality on par with the platform average. We share deployment details and lessons for practitioners facing the exploration-exploitation dilemma under tight resource constraints.
