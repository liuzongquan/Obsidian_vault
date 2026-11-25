---
title: "PRC4D: Physical Relation-Constrained Persistent 4D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32396"
tags: ["PRC4D", "4D重建", "遮挡推理"]
---

# PRC4D: Physical Relation-Constrained Persistent 4D Reconstruction

PRC4D用3D接触与相对运动一致性筛选持久刚性关系，改善遮挡下的4D重建与位姿精度。

[阅读原文](https://arxiv.org/abs/2611.32396)

## 内容

arXiv:2611.32396v1 Announce Type: new
Abstract: A faithful 4D reconstruction should capture both the shape and motion of objects, even when they disappear from view. Existing methods preserve previously observed geometry and extend motion through occlusion using local spatial and motion associations. However, treating short-term contact or shared motion as sufficient evidence of persistent rigidity can introduce incorrect motion constraints and distort overall reconstruction. To address this limitation, we present PRC4D, a physical relation-constrained framework that identifies reliable rigid relations and uses them to maintain spatial consistency through occlusion. PRC4D combines 3D contact and relative motion consistency with sequence-level verification to distinguish persistent couplings from transient interactions. The resulting graph guides observed-pose refinement and motion propagation from visible to occluded components without altering reconstructed geometry. Experiments on diverse real-world multi-object sequences and controlled occlusion simulations demonstrate improved reconstruction accuracy, reduced relative pose errors, and more consistent object configurations under changing visibility.
