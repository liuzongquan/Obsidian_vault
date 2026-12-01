---
title: "Guarded Latent TransFuser with a Risk-Aware Decision Layer: AlpaSim E2E Closed Loop Challenge Technical Report"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40275"
tags: ["GuardLTF", "闭环规划", "nuPlan"]
---

# Guarded Latent TransFuser with a Risk-Aware Decision Layer: AlpaSim E2E Closed Loop Challenge Technical Report

AlpaSim闭环挑战赛夺冠方案，通过道路边界解码与风险决策层将事故场景从103降至45。

[阅读原文](https://arxiv.org/abs/2611.40275)

## 内容

arXiv:2611.40275v1 Announce Type: cross
Abstract: In this technical report, we present GuardLTF, a camera-only Guarded Latent TransFuser planner with a risk-aware decision layer, with which our team, SymPhi, took first place in the nuPlan track of the AlpaSim E2E Closed Loop Challenge 2026. Through an analysis of closed-loop failures, we highlight two key considerations for this track: (i) imperfect camera-only perception, particularly of road boundaries; and (ii) the risk-sensitive nature of closed-loop planning, where a single at-fault collision or off-road exit results in a zero score for the entire scene. To address these challenges, we build GuardLTF on the frozen Latent TransFuser (LTF) with two components: (i) a road-boundary-aware decoder, fine-tuned from LTF's trajectory decoder to keep planned trajectories within the drivable area, with the mapped drivable area used as a training label only; and (ii) a risk-aware decision layer that uses lead-vehicle motion and free-space estimates from a near-field camera detector to guide planning decisions. In paired closed-loop evaluation on a validation set of 3,625 scenes, GuardLTF reduces the incident scenes (off-road exit or at-fault collision) of the LTF planner from 103 to 45 and raises the mean scene score from 0.936 to 0.957 (95% confidence interval of the paired difference [+0.010, +0.028]). On the official test set, GuardLTF reaches a mean scene score of 0.9763 and drives 2.28 km per incident, compared with 0.9205 and 0.83 km for the unchanged LTF planner. Code is available at https://github.com/JiahaoShu/GuardLTF.
