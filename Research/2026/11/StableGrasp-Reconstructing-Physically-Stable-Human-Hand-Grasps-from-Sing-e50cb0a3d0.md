---
title: "StableGrasp: Reconstructing Physically Stable Human Hand Grasps from Single Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09195"
tags: ["StableGrasp", "手部抓取", "可微仿真"]
---

# StableGrasp: Reconstructing Physically Stable Human Hand Grasps from Single Images

提出基于可微仿真的优化框架，将视觉手部姿态与抓取控制分离，最小化抓取动能以获得物理稳定的抓取。

[阅读原文](https://arxiv.org/abs/2610.09195)

## 内容

arXiv:2610.09195v2 Announce Type: replace
Abstract: Reconstructing a physically stable human grasp from a single RGB image is challenging because physically modeling grasps is itself difficult, and the problem requires estimating not only a visually constrained hand pose but also a single static hand control that stabilizes the grasp. Existing methods either model only visual hand geometry without considering physics, or are evaluated with incomplete physical modeling, which limits the physical validity of the resulting grasps. In this paper, we present StableGrasp, a differentiable simulation-based optimization framework that explicitly separates the visual hand pose from a control target that determines the grasping forces. Our method jointly optimizes hand geometry and control by minimizing the kinetic energy of the grasp in a differentiable simulator, while regularizing the hand geometry to preserve visual consistency and geometric plausibility. The reconstructed grasps are substantially more stable under physical simulation with complete physical modeling, while remaining visually consistent with the input images and geometrically plausible. Experiments show that our approach produces far more stable grasps than alternative hand-control strategies, benefiting visual-only grasp reconstruction pipelines by turning their outputs into physically stable grasps.
