---
title: "BLARM: Animating 3D Objects from Video via Blending Latent Rigid Motion Primitives"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.31113"
tags: ["BLARM", "视频驱动动画", "刚性运动基元"]
---

# BLARM: Animating 3D Objects from Video via Blending Latent Rigid Motion Primitives

提出前馈方法BLARM，用学习到的时变刚性运动基元与蒙皮权重从单目视频驱动3D网格动画。

[阅读原文](https://arxiv.org/abs/2608.31113)

## 内容

arXiv:2608.31113v2 Announce Type: replace
Abstract: We introduce BLARM, a feed-forward method for video-driven 3D mesh animation. Given a monocular video and a static object mesh, BLARM predicts a temporally coherent animated mesh whose motion follows the video. Rather than relying on explicit rigs or directly regressing high-dimensional vertex motion, we represent animation using a compact set of learned, time-varying rigid motion components and time-invariant vertex-to-component skinning weights. This yields a low-dimensional deformation space without requiring skeletons, cages, skinning weights, or rig annotations. Our architecture conditions geometry-derived deformation latents on video features through factorized spatial-temporal attention, then decodes rigid transformations blended by predicted skinning weights. Trained with trajectory reconstruction, entropy regularization, and motion-aware contrastive learning, BLARM produces accurate and temporally stable animations while recovering compact, interpretable motion structure from monocular video.
