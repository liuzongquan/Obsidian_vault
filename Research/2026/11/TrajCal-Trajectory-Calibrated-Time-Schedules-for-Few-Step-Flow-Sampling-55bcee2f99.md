---
title: "TrajCal: Trajectory-Calibrated Time Schedules for Few-Step Flow Sampling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25847"
tags: ["TrajCal", "少步采样", "Flow Matching"]
---

# TrajCal: Trajectory-Calibrated Time Schedules for Few-Step Flow Sampling

提出免训练轨迹校准框架TrajCal，用散点搜索优化少步采样时间表，提升与多步参考的一致性。

[阅读原文](https://arxiv.org/abs/2611.25847)

## 内容

arXiv:2611.25847v1 Announce Type: new
Abstract: Flow matching enables high-quality image and video generation, but its iterative sampling process requires repeated evaluations of large neural networks. Existing few-step methods can distort the output and reduce its agreement with a many-step reference. We propose TrajCal, a training-free calibration framework for few-step sampling. Based on scatter search, a well-established metaheuristic for difficult optimization problems, TrajCal starts with diverse seed schedules, deforms and combines these candidates, and selects one fixed schedule by final output fidelity for reuse on new inputs. For both image and video generation, TrajCal achieves higher reference fidelity than all compared baselines at low evaluation budgets while maintaining competitive visual quality. The search is effective even with randomly generated seeds, while trajectory-based seeds further improve fidelity. For cross-style generalization, photography-calibrated schedules also improve fidelity on unseen image styles.
