---
title: "MintFlow: Minimal Trajectory Intervention for Constrained Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.02260"
tags: ["MintFlow", "流匹配", "约束采样"]
---

# MintFlow: Minimal Trajectory Intervention for Constrained Flow Matching

提出MintFlow，在预训练流轨迹上做最小干预以满足约束并保持分布。

[阅读原文](https://arxiv.org/abs/2610.02260)

## 内容

arXiv:2610.02260v2 Announce Type: replace
Abstract: Flow matching models excel at generative modeling, and many downstream applications require their samples to satisfy prescribed constraints, such as observed measurements and physical laws. However, existing constrained samplers often face a trade-off: \textit{enforcing constraints can substantially displace samples from the pretrained data distribution}. To address this trade-off, we introduce \textbf{MintFlow}, a training-free constrained sampling framework that formulates constraint enforcement as a minimal intervention on the pretrained flow trajectory. MintFlow seeks the minimal perturbation of an intermediate flow state such that its subsequent evolution under the pretrained flow field satisfies the target constraint. By minimally perturbing the flow state while keeping the pretrained flow field unchanged, MintFlow enforces the constraint while minimizing unnecessary deviation from the pretrained distribution. An adjoint formulation yields a closed-form expression for this perturbation, eliminating expensive iterative optimization. Furthermore, MintFlow adaptively selects the intervention time to balance the required perturbation magnitude with its amplification by the remaining flow. Across a range of tasks in generative vision and physical system modeling, MintFlow achieves competitive constraint satisfaction while preserving the pretrained generative distribution substantially better than state-of-the-art constrained methods.
