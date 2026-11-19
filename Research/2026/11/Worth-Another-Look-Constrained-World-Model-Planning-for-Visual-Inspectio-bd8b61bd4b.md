---
title: "Worth Another Look:Constrained World-Model Planning for Visual Inspection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24187"
tags: ["世界模型", "视觉巡检", "预算规划"]
---

# Worth Another Look:Constrained World-Model Planning for Visual Inspection

将冻结检测器上的巡检建模为部分可观察下的神经符号观测规划，用递归世界模型加符号约束做束搜索，在8个基准上最多提升28.4 AP。

[阅读原文](https://arxiv.org/abs/2611.24187)

## 内容

arXiv:2611.24187v1 Announce Type: cross
Abstract: Visual inspection in field robotics and environmental monitoring must localize multiple targets under strict compute and sensing caps. Exhaustive sweeps waste calls on absent classes, while myopic and search-free policies stumble over heterogeneous tariff cliffs or discard viewport edits whose value emerges only after re-querying. We formulate inspection over frozen detectors as neuro-symbolic observation planning under partial observability, decoupling a compact recurrent world model (WM) from exact symbolic feasibility and tariff rules. Receding-horizon beam search with online replanning jointly schedules class queries, crops, enhancements, and termination (stop), paired with slack-aware shadow pricing and legal fallback at larger budgets. Across eight terrestrial, optical, and sonar benchmarks, multi-step lookahead outperforms static schedules and search-free offline RL under tight budgets -- gaining up to 28.4 AP percentage points over static priority on RUOD and 15.1 on ARIS -- while dynamic pricing lifts large-budget performance on all eight domains at 11 ms planning cost. Ultimately, pairing lightweight learned dynamics with exact symbolic constraints turns frozen detectors into adaptive, budget-aware inspection agents without retraining.
