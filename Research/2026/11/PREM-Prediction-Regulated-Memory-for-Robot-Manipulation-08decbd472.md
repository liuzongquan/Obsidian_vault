---
title: "PREM: Prediction-Regulated Memory for Robot Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00634"
tags: ["PREM", "视觉记忆", "机器人操作"]
---

# PREM: Prediction-Regulated Memory for Robot Manipulation

PREM用动作条件未来预测调控视觉记忆更新，DOMINO成功率9.63%升至20.74%，RMBench记忆设置升至83.8%。

[阅读原文](https://arxiv.org/abs/2611.00634)

## 内容

arXiv:2611.00634v1 Announce Type: cross
Abstract: A robot's next action can depend on recent motion or earlier visual evidence absent from its current observation. A recurrent visual-memory architecture can retain this history in a visual state, but its usefulness depends on what the state represents and how it is updated with new observations. We introduce Prediction-Regulated Memory (PREM), a framework that uses action-conditioned future prediction to guide both memory learning and updating in vision-language-action policies. During training, predicting future visual features provides temporal supervision for memory learning. During execution, PREM compares current visual features with the prediction made at the preceding decision and uses the spatially normalized prediction discrepancy to regulate updates to the visual state at each spatial location. The updated visual state supplies temporal context for action generation alongside current observations. Built on $\pi\_{0.5}$, PREM improves average success rate from 9.63% to 20.74% on DOMINO dynamic manipulation tasks and from 14.4% to 83.8% on the RMBench M(1) memory-dependent setting. Further evaluations on LIBERO and LIBERO-Pro show improvements in general manipulation and robustness to spatial perturbations. PREM incurs a mean inference overhead of 7.7 ms on a single NVIDIA H800 GPU.
