---
title: "Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36455"
tags: ["H2Flow", "集体运动预测", "超图流匹配"]
---

# Groups Shape Futures, Futures Define Groups: Hypothesis-Conditioned Hypergraph Flow Matching for Collective Motion Forecasting

H2Flow把假设条件化分组融入多假设流匹配，在篮球、橄榄球和足球数据提升集体运动轨迹预测。

[阅读原文](https://arxiv.org/abs/2611.36455)

## 内容

arXiv:2611.36455v1 Announce Type: new
Abstract: Predicting collective motion requires anticipating both where agents will move and which agents will move together. Existing group-aware forecasters infer their interaction structure from the observed motion before generating future hypotheses, even though different futures may involve different groups. We introduce hypothesis-conditioned groups, in which each predicted future forms its own groups as it is generated. Our framework, H$^2$Flow, integrates this principle into multi-hypothesis flow matching. A scene hypergraph encoder captures higher-order interactions in observed motion, while each hypothesis constructs its own multi-scale hypergraphs from its evolving estimate of the future. These groups guide trajectory generation through group tokens and a group-factorized prediction head, coupling the evolution of motion and interaction structure. To promote collective consistency, a hyperedge-level winner-take-all objective selects a shared winning hypothesis for interacting agents without group annotations. Experiments on basketball, American football, and soccer datasets demonstrate improved trajectory accuracy and collective forecasting performance. Analyses confirm that each hypothesis forms the groups of its own predicted future and that the gains come from groups formed from the predicted futures and from scoring the hypotheses on them.
