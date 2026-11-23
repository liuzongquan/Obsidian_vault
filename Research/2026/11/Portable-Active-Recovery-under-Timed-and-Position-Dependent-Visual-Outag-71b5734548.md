---
title: "Portable Active Recovery under Timed and Position-Dependent Visual Outages"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27121"
tags: ["视觉中断恢复", "四旋翼", "主动观测"]
---

# Portable Active Recovery under Timed and Position-Dependent Visual Outages

论文将视觉中断恢复建模为最坏条件主动可观测性问题，提出零重训的可移植恢复模块，在1920次飞行中达88.5%最坏条件完成率。

[阅读原文](https://arxiv.org/abs/2611.27121)

## 内容

arXiv:2611.27121v1 Announce Type: new
Abstract: When a camera blackout depends on physical position rather than elapsed time, stable hovering prevents visual recovery and mission completion. On stereo visual-inertial quadrotors without external localization, an exogenous timed blackout and an endogenous position-dependent dark zone appear identical at loss onset yet require opposite responses: hover-and-wait completes 93/96 timed blackouts but 0/96 spatial outages (13 hard failures), whereas blind continuation traverses many spatial zones yet fails heavily during timed blackouts. We formulate visual-outage recovery as a worst-condition active-observability problem and introduce a portable recovery module at the reference interface of an unchanged host controller with zero retraining. Using deployable telemetry alone, the module coordinates visual-loss detection, jerk-limited braking, bounded backward probing, settled rejoining, height-integral trim, and an optional gated prior-map branch. On a preregistered 48-scene benchmark (1,920 flights), our full MPPI configuration reaches 88.5% [81.2, 94.8] worst-condition completion, outperforming development-selected DATT-L1 by +29.2 pp [17.7, 40.6] and exceeding all six external baselines after Bonferroni correction. Attached without retraining to SimpleFlight, the module lifts worst-condition completion by +17.7 pp [7.3, 28.1] to 86.5% (and 90% across 1.0x/1.25x speeds, 0/80 hard failures). Trace diagnostics reveal that survival hinges on visual-inertial re-acquisition asymmetry at vision return -- not blind IMU drift suppression - and uncover a bias-drift map crossover confirmed on 72 held-out EuRoC windows.
