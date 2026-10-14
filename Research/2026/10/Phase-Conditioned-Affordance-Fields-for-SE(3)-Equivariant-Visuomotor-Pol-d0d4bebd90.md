---
title: "Phase-Conditioned Affordance Fields for SE(3)-Equivariant Visuomotor Policies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17281"
tags: ["PAF", "SE(3)等变", "视觉运动策略"]
---

# Phase-Conditioned Affordance Fields for SE(3)-Equivariant Visuomotor Policies

提出相位条件可供性场，为SE(3)等变视觉运动策略引入局部几何归纳偏置，提升真实机器人任务成功率。

[阅读原文](https://arxiv.org/abs/2610.17281)

## 内容

arXiv:2610.17281v1 Announce Type: cross
Abstract: SE(3)-equivariance provides a useful geometric inductive bias for visuomotor policies, encoding that actions covary with rigid transformations of the observation. However, existing SE(3)-equivariant visuomotor policies build this bias on a global equivariance assumption that treats the entire observation as governed by a single rigid transformation, which breaks down in real-world manipulation tasks where the task-relevant region changes across different objects. We address this by learning a phase-conditioned affordance field (PAF) over the observed point cloud, a per-point score that the SE(3)-equivariant policy uses in two complementary ways. Its score-weighted centroid serves as a learned, phase-conditioned anchor that canonicalizes the observation and the action around the active region, replacing the fixed gripper-frame reference, and the score itself is appended as a per-point feature. This introduces a local geometric inductive bias, while preserving the policy's global SE(3) equivariance. We validate on multiple MimicGen tasks under varying spatial randomization, and PAF consistently improves the success rate of the underlying policy. On multi-object real-robot tasks, PAF outperforms baselines and keeps its lead under lighting variations.
