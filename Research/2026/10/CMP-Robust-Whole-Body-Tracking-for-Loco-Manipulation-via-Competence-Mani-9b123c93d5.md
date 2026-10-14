---
title: "CMP: Robust Whole-Body Tracking for Loco-Manipulation via Competence Manifold Projection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.07457"
tags: ["CMP", "全身跟踪", "OOD鲁棒性"]
---

# CMP: Robust Whole-Body Tracking for Loco-Manipulation via Competence Manifold Projection

提出Competence Manifold Projection，通过帧级安全方案和同构潜在空间防御OOD输入，在腿足移动操作中典型OOD场景存活率提升最多10倍且跟踪退化低于10%。

[阅读原文](https://arxiv.org/abs/2604.07457)

## 内容

arXiv:2604.07457v2 Announce Type: replace-cross
Abstract: While decoupled control schemes for legged mobile manipulators have shown robustness, learning holistic whole-body control policies for tracking global end-effector poses remains fragile against Out-of-Distribution (OOD) inputs induced by sensor noise or infeasible user commands. To improve robustness against these perturbations without sacrificing task performance and continuity, we propose Competence Manifold Projection (CMP). Specifically, we utilize a Frame-Wise Safety Scheme that transforms the infinite-horizon safety constraint into a computationally efficient single-step manifold inclusion. To instantiate this competence manifold, we employ a Lower-Bounded Safety Estimator that distinguishes unmastered intentions from the training distribution. We then introduce an Isomorphic Latent Space (ILS) that aligns manifold geometry with safety probability, enabling efficient O(1) seamless defense against arbitrary OOD intents. Experiments demonstrate that CMP achieves up to a 10-fold survival rate improvement in typical OOD scenarios where baselines suffer catastrophic failure, incurring under 10% tracking degradation. Notably, the system exhibits emergent "best-effort" generalization behaviors to progressively accomplish OOD goals by adhering to the competence boundaries. Project website: https://shepherd1226.github.io/CMP/
