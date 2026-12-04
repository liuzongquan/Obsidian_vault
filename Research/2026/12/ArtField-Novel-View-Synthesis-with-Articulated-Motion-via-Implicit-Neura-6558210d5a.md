---
title: "ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05011"
tags: ["ArtField", "铰接物体", "隐式神经表示"]
---

# ArtField: Novel View Synthesis with Articulated Motion via Implicit Neural Representations

ArtField用单一规范神经场与语义责任头渲染铰接物体，无关节类型先验下每个关节轴误差在0.2度内。

[阅读原文](https://arxiv.org/abs/2612.05011)

## 内容

arXiv:2612.05011v1 Announce Type: new
Abstract: Implicit Neural Representations (INRs) are the standard tool for novel view synthesis of rigid scenes, but articulated objects, whose rigid links move through joints, remain difficult to model. Existing INR-based methods either treat articulation as a generic non-rigid deformation, which lacks kinematic constraints and extrapolates poorly, or assign a separate neural primitive to every link, which fragments the representation and causes artifacts at joint boundaries. We propose ArtField, a framework that renders articulated objects at novel views and novel articulation states from posed multi-view images of two endpoint configurations. ArtField represents the whole object in a single canonical neural field with a semantic responsibility head, so that individual parts are rigidly transformed through composite rendering without any per-part network. The responsibility head is supervised by an interchangeable, uncertainty-aware front end: a vision-language agent names the rigid parts, prompts SAM3 with positive and negative points, and re-prompts the views that fail a multi-view consistency check. Views that are never approved are excluded from supervision, and the accepted part masks are frozen before training. Articulation is recovered without a joint-type prior as a general SE(3) transform by geometry-seeded Monte Carlo search and gradient refinement, and converted to a screw representation for joint reporting and motion interpolation. A guarded dual-state refinement then improves endpoint appearance while rolling back any update that degrades the recovered geometry or motion. On the public SAPIEN and DTA datasets, ArtField recovers every joint axis to within 0.2 degrees without a type prior, renders the best novel views among methods that use posed RGB only, and on the DTA dataset outperforms depth-supervised baselines that are given the joint types.
