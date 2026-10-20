---
title: "Calibration-risk routing for controlled world-model adaptation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.01001"
tags: ["MC-WM", "世界模型", "校准风险"]
---

# Calibration-risk routing for controlled world-model adaptation

提出模型校正世界模型MC-WM，将目标数据分成拟合、选择与校准三部分并按标准化校准风险部署模型族，在三个MuJoCo漂移设定上评测。

[阅读原文](https://arxiv.org/abs/2610.01001)

## 内容

arXiv:2610.01001v2 Announce Type: replace
Abstract: Model-based reinforcement learning (MBRL) can exploit simulated experience, but a simulator-to-target shift creates a model-selection problem: correcting the simulator and fitting the target directly can each fail under limited target data. We introduce the Model-Corrected World Model (MC-WM), which separates initial target data into disjoint fit, selection, and calibration partitions and deploys the family with lower standardized calibration risk. A learned confidence signal and deterministic validity predicates weight one-step imagined policy updates without rewriting physical rewards. We evaluate 540 unique reported run cells across three controlled Multi-Joint dynamics with Contact (MuJoCo) shifts; one exact-routing cell was repeated after a pre-deployment artifact gate, giving 541 completed executions.
