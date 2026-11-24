---
title: "Polarity--Time Interaction and Multi-Level Reliability for Event-Based Spacecraft Pose Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.36625"
tags: ["事件相机", "航天器位姿", "SPADES"]
---

# Polarity--Time Interaction and Multi-Level Reliability for Event-Based Spacecraft Pose Estimation

提出可靠性感知的事件相机航天器位姿估计框架，结合极性-时间交互与序列级权重，SPADES测试集综合位姿得分0.0474。

[阅读原文](https://arxiv.org/abs/2610.36625)

## 内容

arXiv:2610.36625v2 Announce Type: replace
Abstract: Sparse event responses produce uneven keypoint errors whose effects on spacecraft pose depend on correspondence geometry and the reliability of successive observations. We present a reliability-aware framework connecting polarity--time localization, geometric recovery, event--CAD refinement, and trajectory optimization. A three-branch representation combines positive events, negative events, and recent-event timing through cross-branch attention and gating, followed by spatiotemporal aggregation. An ordered semantic-point head estimates relative correspondence precision for geometrically constrained pose recovery. Event-edge and CAD-projection agreement then guide local pose refinement under keypoint-geometry safeguards. At the sequence level, a ten-dimensional descriptor combines heatmap shape, reprojection consistency, and geometric conditioning to set time-aligned observation scales. On the official SPADES challenge test set, the complete system achieves a combined pose score of 0.0474, approximately 5.4\% below PASAN+IRIS. Validation ablations reduce the score from 0.0772 for base localization with uniform PnP to 0.0514 for the complete cascade; on identical single-frame observations, quality weighting reduces the score from 0.0549 with constant-weight optimization to 0.0514.
