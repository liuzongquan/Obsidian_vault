---
title: "IntentDelta: A Human-Constructed Benchmark for Evolving User Intent"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33806"
tags: ["IntentDelta", "意图演化基准"]
---

# IntentDelta: A Human-Constructed Benchmark for Evolving User Intent

论文发布IntentDelta基准，含WebShop与TravelPlanner上638条轨迹3766轮对话及累积意图状态，评测11个Agent意图恢复率仅33.1%-44.7%。

[阅读原文](https://arxiv.org/abs/2610.33806)

## 内容

arXiv:2610.33806v1 Announce Type: new
Abstract: Language-model agents must adapt as users revise their requirements and priorities during complex tasks. We introduce IntentDelta, a human-constructed multi-turn benchmark with 638 trajectories and 3,766 turns across WebShop and TravelPlanner. Each turn pairs a user utterance with a cumulative intention state and human reference actions. The trajectories are cross-verified and cover feasibility- and preference-driven changes in constraints and priorities. We evaluate eleven agents on intention recovery and action quality. Average Intention Recovery is 33.1\% in TravelPlanner and 44.7\% in WebShop, while average Action Score is 31.6% and 41.0%, respectively. Agents struggle to preserve earlier requirements and distinguish soft preferences from must-have constraints. Correct intention recovery also does not guarantee successful execution, highlighting challenges in translating evolving user intentions into actions.
