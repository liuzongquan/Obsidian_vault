---
title: "RVLoss: Runoff Vote Loss for Self-Supervised LiDAR Scene Flow Estimation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.18864"
tags: ["RVLoss", "LiDAR场景流", "自监督"]
---

# RVLoss: Runoff Vote Loss for Self-Supervised LiDAR Scene Flow Estimation

提出两阶段投票的自监督损失RVLoss，强制运动刚性约束，Argoverse2场景流误差从0.202降至0.163。

[阅读原文](https://arxiv.org/abs/2608.18864)

## 内容

arXiv:2608.18864v2 Announce Type: replace
Abstract: LiDAR scene flow estimates point-wise motion between two consecutive scans, referred to as the source and target. Leading self-supervised methods typically minimize the Chamfer loss, the nearest-neighbor distance between the flow-compensated source and the target. However, nearest-neighbor search does not enforce motion rigidity, often leading to inconsistent flows within object instances. Existing approaches address this issue with additional regularization terms, but flow consistency among points remains limited, especially for large objects. We propose RVLoss, a self-supervised loss that incorporates motion rigidity by design through a runoff vote mechanism. Our key observation is that the point-wise motion, calculated from nearest-neighbor search, can often be grouped into a small set of dominant flow candidates by voting (top-k voting). Furthermore, when compensating the source by these candidates, the flow that best represents the underlying rigid motion often yields the highest consensus after a second voting (top-1 voting). Based on this insight, we incorporate the two-stage runoff vote into loss design and create cluster-wise rigid flows and free-form flows as pseudo-labels for self-supervised learning. RVLoss can be seamlessly integrated into existing feedforward architectures. Experiments on the Argoverse2 2026 Scene Flow Challenge show that models trained with RVLoss achieve state-of-the-art performance among self-supervised approaches, outperforming baseline models trained with alternative loss designs by 20% and reducing the mean dynamic normalized end-point error from 0.202 to 0.163. Moreover, cross-dataset evaluations demonstrate consistent performance improvements across four additional datasets. Code is available at https://github.com/tudelft-iv/RVLoss.
