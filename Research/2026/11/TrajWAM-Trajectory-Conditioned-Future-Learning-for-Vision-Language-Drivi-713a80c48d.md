---
title: "TrajWAM: Trajectory-Conditioned Future Learning for Vision-Language Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24192"
tags: ["TrajWAM", "自动驾驶", "BEV预测"]
---

# TrajWAM: Trajectory-Conditioned Future Learning for Vision-Language Driving

提出TrajWAM，通过轨迹条件BEV未来预测辅助视觉语言驾驶规划，Bench2Drive全部220条路线驾驶分数达91.53。

[阅读原文](https://arxiv.org/abs/2611.24192)

## 内容

arXiv:2611.24192v1 Announce Type: new
Abstract: World Action Models (WAMs) connect future scene prediction with action planning for autonomous driving. Each driving record pairs an executed ego trajectory with its observed future, providing a factual outcome for learning this connection. We present TrajWAM, a trajectory-conditioned WAM that improves vision-language driving through auxiliary bird's-eye-view (BEV) future learning. An ego-trajectory query conditions DINOv3-aligned BEV predictions from shared planner representations. Training combines factual reconstruction under the executed trajectory with one-sided feature separation under an unlabeled perturbed trajectory. Together, these objectives train the shared planner to generate driving waypoints. Native inference directly generates waypoints and bypasses the auxiliary future-prediction branch. On all 220 Bench2Drive routes, TrajWAM achieves 91.53 Driving Score and 75.45% Success Rate, exceeding a schedule-matched planning-only fine-tuning baseline by 5.31 Driving Score points and eight successful routes.
