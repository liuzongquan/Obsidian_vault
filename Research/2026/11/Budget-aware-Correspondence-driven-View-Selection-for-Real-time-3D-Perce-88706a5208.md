---
title: "Budget-aware Correspondence-driven View Selection for Real-time 3D Perception of Mobile Robots"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11809"
tags: ["BCVS", "视角选择", "3D感知"]
---

# Budget-aware Correspondence-driven View Selection for Real-time 3D Perception of Mobile Robots

提出BCVS无位姿视角选择算法，基于对应关系评分并抑制近重复帧，CPU上22+ FPS。

[阅读原文](https://arxiv.org/abs/2611.11809)

## 内容

arXiv:2611.11809v1 Announce Type: cross
Abstract: 3D visual perception and scene reconstruction are critical for autonomous robots and intelligent transportation, yet real-world deployments often generate long, redundant image sequences that hinder downstream processing. This report investigates BCVS (budget-aware correspondence-driven view sampling), a pose-free view selection algorithm that offers 22+ FPS on a CPU, enabling online filtering for efficient 3D perception by mobile robots. Unlike existing approaches that rely on full structure-from-motion (SfM) pipelines or camera pose estimation, BCVS employs a purely correspondence-based scoring strategy that prioritizes view novelty while maintaining sufficient overlap for geometric stability. Given a user-specified budget, BCVS iteratively selects the most distinct frames and suppresses near-duplicates, producing compact subsets that preserve connectivity and minimize reconstruction loss. Extensive experiments on benchmark show that BCVS outperforms CPU-friendly baselines at tight budgets and remains competitive as budgets scale. Field trials with large aerial and marine robotics data further validate its practicality and scalability: BCVS reduces redundancy up to 16% while sustaining robust SfM registration and high-quality 3D reconstructions.
