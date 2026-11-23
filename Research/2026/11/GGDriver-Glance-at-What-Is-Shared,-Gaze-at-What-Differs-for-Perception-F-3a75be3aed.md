---
title: "GGDriver: Glance at What Is Shared, Gaze at What Differs for Perception-Free Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27330"
tags: ["GGDriver", "端到端规划", "自动驾驶"]
---

# GGDriver: Glance at What Is Shared, Gaze at What Differs for Perception-Free Planning

论文提出GGDriver让每条候选轨迹自行选取沿线视觉证据用于细化与排序，在三个规划器与多个基准上提升规划表现。

[阅读原文](https://arxiv.org/abs/2611.27330)

## 内容

arXiv:2611.27330v1 Announce Type: new
Abstract: A planner deciding whether to turn left or continue straight needs to inspect different parts of the scene for each maneuver. Yet many end-to-end driving planners evaluate every candidate trajectory against the same compressed scene representation. We let each candidate select the visual evidence used to refine and score it. A global glance first produces trajectory hypotheses from shared scene features. We then project a corridor around each trajectory into the camera views and use the resulting mask to attend to patch features at the backbone's native resolution. After refinement, the scorer projects each final proposal again and ranks it using evidence along its own path. This geometric selection requires only the predicted trajectory and camera calibration. On three planners with different scene representations (learned registers, a perception-supervised bird's-eye-view grid, and a coarse image-token grid), adding this gaze improves planning scores. In ablations, path-aligned patches outperform both a matched number of randomly selected patches and attention over all patches. Using the gaze for ranking yields larger gains than using it for refinement alone. With a ViT-S backbone and no perception labels, GGDriver achieves a rater feedback score of 8.110 on the WOD-E2E test set, 94.2 PDMS on NAVSIM-v1, 48.6 EPDMS on NAVSIM-v2, and a closed-loop Driving Score of 72.18 on Bench2Drive.
