---
title: "ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40621"
tags: ["ActTrail", "动作忠实视频", "点轨迹"]
---

# ActTrail: Action-Faithful Video World Modeling with Predicted Point Trajectories

提出ActTrail，预测稠密点轨迹作为动作条件生成视频，BridgeData位移误差降42.4%。

[阅读原文](https://arxiv.org/abs/2611.40621)

## 内容

arXiv:2611.40621v1 Announce Type: new
Abstract: Video world models enable robots to anticipate action consequences, yet visually realistic predictions can still depict motion that differs from actual execution. We introduce ActTrail, which predicts cumulative 2D displacements for a dense set of initial-frame points from an initial RGB image and an action sequence. This translates low-dimensional robot controls into explicit multi-step motion guidance for video generation. Point tracks and adjacent-frame optical flow extracted from training videos provide complementary supervision for cumulative displacement and stepwise motion, respectively. A trajectory fusion module aggregates visual features along predicted paths, writes per-step updates back to their spatial locations, and merges them within the latent time slots of a video diffusion transformer, preserving action-step motion guidance under temporal compression. Experiments on BridgeData V2 and LIBERO demonstrate improved motion fidelity and visual quality in dynamic regions, including a 42.4% reduction in mean cumulative displacement error on BridgeData V2 relative to DreamDojo. Across 52 real-robot trials, human success/failure judgments based on ActTrail's predicted videos agree with recorded execution outcomes in 94.2% of cases, compared with 82.7% for DreamDojo.
