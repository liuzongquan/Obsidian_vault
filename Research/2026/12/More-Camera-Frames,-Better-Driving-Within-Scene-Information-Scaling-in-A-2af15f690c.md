---
title: "More Camera Frames, Better Driving? Within-Scene Information Scaling in Autonomous Driving"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.10388"
tags: ["自动驾驶", "时序采样", "信息缩放"]
---

# More Camera Frames, Better Driving? Within-Scene Information Scaling in Autonomous Driving

用时间采样频率作为受控变量研究场景内信息缩放，验证最优采样频率随模型容量上升，与有限容量模型预测一致。

[阅读原文](https://arxiv.org/abs/2605.10388)

## 内容

arXiv:2605.10388v2 Announce Type: replace
Abstract: Autonomous driving requires models to learn complex interactions among the ego vehicle, surrounding agents, and dynamic environments from continuously evolving driving processes. Existing work focuses on scaling model capacity and training information exposure, largely treating driving scenes as the fundamental unit of training information. How the information exposed within each scene should scale with model capacity remains underexplored. We study within-scene information scaling, using temporal sampling frequency as a controlled probe to vary camera-frame density within fixed driving scenes. We formulate a minimal information-capacity model that captures the interaction among bounded driving-relevant information, increasing driving-irrelevant exposure, and finite model capacity. Under its assumptions, the model predicts that the preferred temporal sampling frequency increases with model capacity. We conduct controlled frequency sweeps across model families and driving datasets. Within the E2EDriver family, increasing capacity raises the preferred temporal sampling frequency for ADE/FDE. At fixed capacity, increasing driving-irrelevant exposure through added noise lowers that frequency. These targeted interventions support the capacity-dependent prediction and finite-capacity competition in our model. AutoVLA benefits from denser temporal sampling even after additional optimization on sparse data. DriveVLA-W0 recovers much of its EPDMS gap through longer training on sparse anchors. Cross-model comparisons, including structured-input HiVT, distinguish strong driving performance under sparse temporal exposure from gains through denser sampling.
