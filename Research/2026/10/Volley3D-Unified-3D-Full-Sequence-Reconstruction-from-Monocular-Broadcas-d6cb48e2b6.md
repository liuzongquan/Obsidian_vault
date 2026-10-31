---
title: "Volley3D: Unified 3D Full-Sequence Reconstruction from Monocular Broadcasts"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38358"
tags: ["Volley3D", "排球重建", "单目广播"]
---

# Volley3D: Unified 3D Full-Sequence Reconstruction from Monocular Broadcasts

提出面向单目排球转播的无3D监督流程，结合跳跃检测、子轨迹分割与碰撞匹配重建3D球与球员轨迹。

[阅读原文](https://arxiv.org/abs/2610.38358)

## 内容

arXiv:2610.38358v1 Announce Type: new
Abstract: 3D reconstruction from single-view sports broadcast is a pivotal capability for automated analytics and immersive AR/VR replays, yet notoriously ill-posed due to difficult-to-calibrate moving cameras and depth ambiguity. Unlike widely studied racket sports, team sports such as volleyball feature unpredictable multi-contact sequences and high altitude jumps. These dynamics categorically invalidate the standard planar projection assumptions relied upon by existing methods. To resolve these limitations without 3D training supervision, we propose a complete, physics-grounded pipeline tailored to monocular broadcast volleyball. First, we include a correction module to the perspective drift induced by ground-plane projection by coupling temporal jump spotting with Newtonian interpolation for 3D player placement. Second, for 3D ball trajectory estimation, we design a dedicated sub-trajectory segmentation architecture alongside a collision-matching algorithm. By anchoring physical equations to reconstructed 3D hand vertices, we lift noisy ball 2D detections into a spatiotemporally coherent 3D scene. Evaluations on multi-camera benchmarks demonstrate our approach significantly reduces 3D spatial drift compared to 2D-reprojection baselines.
