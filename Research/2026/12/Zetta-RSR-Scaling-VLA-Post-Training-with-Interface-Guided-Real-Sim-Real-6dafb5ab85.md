---
title: "Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41455"
tags: ["Zetta-RSR", "真仿真实", "VLA后训练"]
---

# Zetta-RSR: Scaling VLA Post-Training with Interface-Guided Real-Sim-Real Data Collection

提出Zetta-RSR真实仿真真实数据闭环，6小时人工采集等效48小时，OOD成功率提升51.6点。

[阅读原文](https://arxiv.org/abs/2611.41455)

## 内容

arXiv:2611.41455v2 Announce Type: replace-cross
Abstract: Continual post-training of vision-language-action (VLA) models is constrained by the cost of human data collection. We propose Zetta-RSR, which bootstraps multiple rounds of autonomous data collection and training through Real--Sim--Real from a small set of human demonstrations. In simulation, the agent explicitly explores the VLA's capability boundary and constructs skill interfaces grounded in states observable across domains to guide skill handoff and failure recovery on the real robot. Verified real-world corrective trajectories are used to post-train the VLA, and its updated capability boundary guides exploration in the next round, progressively transforming the agent's external assistance into the policy's autonomous action capabilities. In evaluations on an ARX Lift robot with pi0.5 and GR00T, Zetta-RSR uses 6 hours of additional human effort to collect valid trajectories equivalent to 48 hours of human data collection, and improves OOD success rate by 51.6 percentage points while reducing agent takeover rate by 24.3 percentage points through multiple iterations.
