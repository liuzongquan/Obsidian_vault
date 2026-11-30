---
title: "GuidedWAM: Training-Free Energy Guidance for World Action Models in Autonomous Driving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.07912"
tags: ["GuidedWAM", "能量引导", "NAVSIM"]
---

# GuidedWAM: Training-Free Energy Guidance for World Action Models in Autonomous Driving

提出免训练框架GuidedWAM，在采样时以可微能量向冻结的世界动作模型注入驾驶目标，NAVSIM v2 hard-split上三个模型提升2.2至3.8 EPDMS。

[阅读原文](https://arxiv.org/abs/2611.07912)

## 内容

arXiv:2611.07912v2 Announce Type: replace
Abstract: World action models (WAMs) for autonomous driving couple the driving policy and the visual world model in a single generative network whose objectives are fixed post-training. Conditioning on a new driving objective requires retraining. We study energy guidance as a general mechanism and present GuidedWAM, a model-agnostic framework for injecting driving objectives into frozen WAMs at sampling time. Our framework constructs each objective as differentiable energies on the sampler's intermediate clean-action estimate, which needs only forward access to the frozen model. On the NAVSIM v2 hard-split, guidance improves all three frozen, publicly released WAMs by 2.2 to 3.8 EPDMS over multi-seed experiment, and adds less than 10% to the sampling time per step.These results position energy guidance as a practical post-training control channel for WAMs.
