---
title: "SEEK-VAU: Towards Evidence-Faithful Video Anomaly Understanding via Agentic Search"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04554"
tags: ["SEEK-VAU", "视频异常理解", "Agent搜索"]
---

# SEEK-VAU: Towards Evidence-Faithful Video Anomaly Understanding via Agentic Search

将视频异常理解重构为有界预算的Agent搜索-验证协议，并发布SEEK-Bench基准。

[阅读原文](https://arxiv.org/abs/2611.04554)

## 内容

arXiv:2611.04554v1 Announce Type: new
Abstract: Most video anomaly understanding (VAU) systems still infer anomaly judgments from evidence collected in a feed-forward way under predefined rules, typically sampled frames, or events clustered from such frames. This protocol fails when the collected evidence is incomplete under imperfect predefined rules, because once reasoning begins the model can no longer search for the missing evidence. We address this limitation with SEEK-VAU, which reframes VAU as an agentic search-and-verify interaction protocol under a bounded search budget: instead of passively reasoning over pre-collected evidence, the policy actively gathers evidence across the three stages of an anomaly event chain (precursor, trigger, and aftermath) and verifies its sufficiency before finalization, turning event-chain completeness into an explicit design rather than an outcome of predefined rules. A bounded budget caps the cost of this search, but does not by itself teach the policy where to look or when to stop. To make this behavior learnable, we introduce evidence-faithful counterfactual verification (EFCV), which rewards selected evidence that remains supportive, compact, and necessary under counterfactual verification. We further introduce SEEK-Bench, featuring video-level episodes with temporal interval annotations, semantic QA and event-chain stage labels. Together, SEEK-VAU and SEEK-Bench establish a strong foundation for evidence-faithful and actively verifiable VAU.
