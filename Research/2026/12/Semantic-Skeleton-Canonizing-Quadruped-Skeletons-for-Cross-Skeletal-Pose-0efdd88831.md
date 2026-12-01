---
title: "Semantic-Skeleton: Canonizing Quadruped Skeletons for Cross-Skeletal Pose Forecasting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38100"
tags: ["Semantic-Skeleton", "四足姿态预测", "跨骨架"]
---

# Semantic-Skeleton: Canonizing Quadruped Skeletons for Cross-Skeletal Pose Forecasting

提出图拓扑规范化框架将不同四足骨架映射到共享骨架，跨骨架姿态预测MPJPE平均降49%。

[阅读原文](https://arxiv.org/abs/2611.38100)

## 内容

arXiv:2611.38100v1 Announce Type: new
Abstract: Pose forecasting predicts future poses from observed motion, but existing methods typically assume fixed skeletal structures, limiting cross-species generalization. We propose Semantic-Skeleton, a graph-based framework for cross-skeletal 3D quadruped pose forecasting. Our method uses graph topology to map diverse quadruped skeletons into a shared canonical skeleton, allowing a single forecasting model to operate across inconsistent skeletal layouts. We pair this representation with a diffusion-based forecasting model to generate long-horizon motion predictions. We evaluate it on AnimalSyn3D across multiple forecasting horizons, motion subsets, and unseen-animal experiments. Across horizons, Semantic-Skeleton achieves an MPJPE of 0.05-0.08 meters and a PCP of 80%-87%. Compared with pose forecasting baselines evaluated under per-animal skeleton permutations, our method substantially improves both positional and structural accuracy, reducing MPJPE by 49.0% on average and improving PCP by 20.8%. In the unseen-animal setting, our method reduces MPJPE by 51.0\% on average, demonstrating stronger cross-skeleton generalization. We further validate Semantic-Skeleton on the real-world PFERD and AcinoSet datasets, where a shared cross-species model achieves performance comparable to species-specific models. These results show that structural canonization improves cross-skeletal forecasting, marking a step toward subject-agnostic animal pose forecasting across different skeletal structures. Code is available at https://github.com/AneeqCML/Semantic-Skeleton.git.
