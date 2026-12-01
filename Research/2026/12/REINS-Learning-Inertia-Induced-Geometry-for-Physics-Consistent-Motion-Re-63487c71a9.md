---
title: "REINS: Learning Inertia-Induced Geometry for Physics-Consistent Motion Representation in Clinical Gait Phenotyping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38384"
tags: ["REINS", "步态分析", "帕金森"]
---

# REINS: Learning Inertia-Induced Geometry for Physics-Consistent Motion Representation in Clinical Gait Phenotyping

用广义惯性矩阵构建黎曼几何运动表征，提升帕金森步态识别与UPDRS严重度相关性。

[阅读原文](https://arxiv.org/abs/2611.38384)

## 内容

arXiv:2611.38384v1 Announce Type: new
Abstract: Parkinson's disease and other gait-related neurological disorders manifest in subtle but biomechanically meaningful changes in how patients move, making computational gait phenotyping a valuable tool for clinical assessment. Yet existing latent representations of motion are typically learned from data alone and miss the biomechanical structure that gives clinical motion its diagnostic meaning, leaving them vulnerable when training cohorts are small or acquisition sites differ. We propose REINS (Riemannian Embedding for INertia-induced Motion Spaces), an Euler-Lagrange informed motion representation that uses the generalized inertia matrix of articulated systems to define a biomechanically grounded geometry on configuration space. Because kinetic energy is itself a quadratic form in velocity weighted by the inertia matrix, this metric is a mechanically determined Riemannian structure, and REINS learns a latent embedding of the resulting structured space. By defining the representation space itself through rigid-body dynamics rather than enforcing physics as a post-hoc penalty, REINS aligns the geometry of motion representation with the same physical laws clinicians rely on to interpret gait. On Parkinson's disease (PD) gait analysis, REINS measures deviation from healthy motion as a Riemannian distance under the inertia-induced metric, and improves healthy-control (HC) vs. PD discrimination and Unified Parkinson's Disease Rating Scale (UPDRS) gait severity correlation. Code is available at https://github.com/DominoAI-Lab/REINS-NeurIPS-2026.
