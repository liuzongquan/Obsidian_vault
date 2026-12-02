---
title: "Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01125"
tags: ["Anchor4D", "网格动画", "测地线注意力"]
---

# Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation

提出Anchor4D由单目视频驱动静态网格动画，用测地线感知注意力减少接触部位误耦合，误差较最强基线显著下降。

[阅读原文](https://arxiv.org/abs/2612.01125)

## 内容

arXiv:2612.01125v1 Announce Type: new
Abstract: We aim to turn a static 3D mesh into a production-ready animated asset. To this end, we present Anchor4D, which animates a given mesh from a monocular video. It keeps the mesh's topology and per-vertex correspondence, and needs no skeleton or template. Existing motion latents can couple parts that merely touch, such as a hand resting on a hip, even with topology-aware vertex features. Yet a surface point moves with its neighbors along the surface. We therefore propose geodesic-aware attention, which uses component-aware surface anchors and biases attention scores by geodesic distance. A motion VAE built on this module compresses an animation into surface-anchored tokens and decodes them into mesh motion, and a flow-matching generator predicts these tokens from video. Anchor4D reduces VAE maximum per-vertex and L1 Chamfer errors by 53% and 17%, and generation trajectory error by 40% against the strongest baselines, taking about 4 s per clip. It also enables text-, image- and 3D-to-4D generation. Project page: https://tianhang-cheng.github.io/Anchor4D/
