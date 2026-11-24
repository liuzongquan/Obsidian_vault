---
title: "DriveTTO: Understanding Search and Selection in Test-Time Trajectory Optimization for End-to-End Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29205"
tags: ["DriveTTO", "轨迹优化", "端到端驾驶"]
---

# DriveTTO: Understanding Search and Selection in Test-Time Trajectory Optimization for End-to-End Driving

提出免训练DriveTTO在原生轨迹附近搜索与选择，Navtest零分率由1.63%降至1.13%，达95.54 PDMS。

[阅读原文](https://arxiv.org/abs/2611.29205)

## 内容

arXiv:2611.29205v1 Announce Type: cross
Abstract: In difficult driving scenes, a learned scorer can select a poor trajectory from a fixed pool even when a better candidate is available. Nearby vehicles and road boundaries can also leave only a narrow range of high-scoring maneuvers. These constraints vary with the scene and are difficult to cover exhaustively during training. We introduce DriveTTO, a training-free method that searches around native proposals and checks each proposed refinement against a retained trajectory. A frozen scorer evaluates completed paths at the endpoints they actually reach, guiding resampling in progressively smaller neighborhoods. From a shared reference, one branch draws on planner proposals and another perturbs vehicle controls. DriveTTO blends their poses at matching times and accepts a branch or fusion update only when both frozen scorers predict a gain. On Navtest, DriveTTO recovers nonzero predictive driver model scores (PDMS) in 51.35% of native zero-score cases on average. Accounting for new failures, the zero-score rate falls from 1.63% to 1.13%. Benchmark-specific configurations achieve 95.54 PDMS and 92.30 extended PDMS (EPDMS) on Navtest, 57.10 EPDMS on Navhard, and 40.1 HD-Score on HUGSIM under observed commands. With a single frozen scorer, DriveTTO-S improves all six evaluated planners on both Navtest and Navhard.
