---
title: "Stop Early, Stay Simple: Evidence Acquisition for Power System Fault and Attack Diagnosis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21695"
tags: ["电力诊断", "证据获取", "DQN"]
---

# Stop Early, Stay Simple: Evidence Acquisition for Power System Fault and Attack Diagnosis

构建主动证据获取基准，发现学习策略在两组电力诊断基准上不优于熵停止等简单规则。

[阅读原文](https://arxiv.org/abs/2611.21695)

## 内容

arXiv:2611.21695v1 Announce Type: cross
Abstract: Diagnostic models for cyber-physical power systems usually inspect every telemetry source for every event, although some events are clear from one source and others need several. We ask when a learned policy for choosing that evidence is worth its added complexity. To answer this, we present ActiGrid, a benchmark framework for active evidence acquisition that pairs a classifier trained to tolerate missing modalities with a Double Deep Q-Network (DQN), which either requests another source or stops and diagnoses but never operates grid actuators. On the public TU Delft digital substation and MSU/ORNL power system attack benchmarks, we compare the DQN with fixed subsets and orders, calibrated entropy stopping, a greedy value of information rule, and tree ensembles trained per subset. The learned policy does adapt to what it observes, yet it is statistically indistinguishable from entropy stopping on TU Delft and Pareto dominated by simple controls on MSU/ORNL, while compact subset classifiers outperform it while reading fewer sources on both benchmarks. Entropy stopping run over those subset classifiers reaches the highest mean Macro-F1 on TU Delft (0.928 while reading 57% of the sources) but brings no saving over a static three source subset on MSU/ORNL, where no method exceeds 0.45 Macro-F1. Selective acquisition can pay off, but on these benchmarks it does not need a learned policy.
