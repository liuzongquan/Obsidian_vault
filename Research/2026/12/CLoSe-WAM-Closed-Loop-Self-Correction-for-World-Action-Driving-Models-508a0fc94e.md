---
title: "CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05381"
tags: ["CLoSe-WAM", "闭环自校正", "驾驶世界模型"]
---

# CLoSe-WAM: Closed-Loop Self-Correction for World-Action Driving Models

提出CLoSe-WAM闭环自校正驾驶世界动作模型，NavSafe闭环基准16B模型驾驶得分75.8。

[阅读原文](https://arxiv.org/abs/2612.05381)

## 内容

arXiv:2612.05381v1 Announce Type: new
Abstract: Driving world-action models (WAMs) jointly generate future video and vehicle trajectories. A WAM trained on human driving logs sees the outcomes of the driver's actions but receives no feedback on its own plans. We introduce CLoSe-WAM, which uses closed-loop self-correction to improve both the plans it generates and how closely the vehicle follows them. During training, the WAM drives in scenes reconstructed from real logs until a privileged teacher takes over. This slow loop trains the WAM on both the teacher's recovery trajectory and the video rendered along it. In a second round, we train on counterfactual pairs of drives through the same scene. For example, the teacher demonstrates how to respond both when a lead vehicle brakes and when it keeps moving. At deployment, the fast loop compares requested turns with measured heading changes and increases the lateral displacement of the next plan when the vehicle consistently turns less than requested. This calibration requires neither retraining nor a controller model. On the NavSafe closed-loop benchmark, our 16B model achieves a mean driving score of 75.8 across three evaluation seeds, setting a new state of the art for both world-action models and end-to-end planners.
