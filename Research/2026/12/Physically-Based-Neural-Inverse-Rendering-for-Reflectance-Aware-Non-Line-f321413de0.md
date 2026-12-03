---
title: "Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03146"
tags: ["非视域成像", "逆渲染", "反射率"]
---

# Physically Based Neural Inverse Rendering for Reflectance-Aware Non-Line-of-Sight Reconstruction

提出神经逆渲染框架，从瞬态非视域测量中同时恢复隐藏场景几何与反射率。

[阅读原文](https://arxiv.org/abs/2612.03146)

## 内容

arXiv:2612.03146v1 Announce Type: cross
Abstract: A transient non-line-of-sight (NLOS) measurement encodes both the geometry and the reflectance properties of a hidden scene. Existing NLOS reconstruction methods, however, collapse reflectance into an isotropic intensity volume. In this work, we propose a neural inverse rendering framework that recasts NLOS imaging as a reflectance-recovery problem without any change to the capture hardware. We formulate this reconstruction problem in both the real and the virtual wave domains by using a physics-based inversion method as an initialization, and refining this initialization with a neural scene representation that predicts additional reflectance parameters. To optimize these parameters, we introduce a physically based differentiable transient rendering pipeline in NLOS space. Experiments on synthetic and real datasets show that our method improves reconstruction quality and recovers interpretable reflectance maps beyond geometry alone.
