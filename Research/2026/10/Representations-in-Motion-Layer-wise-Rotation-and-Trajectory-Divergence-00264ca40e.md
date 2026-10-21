---
title: "Representations in Motion: Layer-wise Rotation and Trajectory Divergence in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25574"
tags: ["表示旋转", "事实性", "轨迹分析"]
---

# Representations in Motion: Layer-wise Rotation and Trajectory Divergence in LLMs

发现LLM中事实性方向随层旋转，单次试验轨迹分叉点对应聚合旋转起点，可预测目标任务与行为。

[阅读原文](https://arxiv.org/abs/2610.25574)

## 内容

arXiv:2610.25574v1 Announce Type: new
Abstract: Recent work suggests that activation dynamics--how representations change during inference--might be more revealing about language model behavior than static readouts from individual layers. In this work, we investigate the layer-wise evolution of representations of factuality, using true and false statements when the model is prompted to either lie or to be honest. We report a geometric phenomenon in which the factuality directions extracted from the lying and honest conditions appear to rotate away from each other across layers. We find that such layer-wise rotation also occurs in a task that requires the model to take different visual perspectives in the 3D world, suggesting that the rotation phenomenon might be indicative of manipulating conceptual spaces in general, rather than unique to factuality. We then investigate the "real time" transformation of conceptual representations on a trial-to-trial basis. We show that it is possible to make strong predictions about the model's target task and behavior from trajectories alone. In addition, diverging points in single-trial trajectories correspond to the onset of rotation in aggregated-trial analysis. Finally, we show that both rotation and divergent trajectories occur in more naturalistic settings in which models are not overtly prompted to "lie" but rather report false statements in the course of completing a different task.
