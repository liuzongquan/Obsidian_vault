---
title: "3D Gaussian Splatting within Self-Learned Neural View-Dependent Color Fields"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03114"
tags: ["3DGS", "神经颜色场", "新视角合成"]
---

# 3D Gaussian Splatting within Self-Learned Neural View-Dependent Color Fields

在自学习神经视角相关颜色场中约束3D高斯泼溅，改善几何细节与漂浮物问题。

[阅读原文](https://arxiv.org/abs/2611.03114)

## 内容

arXiv:2611.03114v2 Announce Type: replace
Abstract: 3D Gaussian Splatting (3DGS) has become a vital tool in novel view synthesis. 3D Gaussian functions with attributes like color, opacity, and scale are stacked together to explicitly model a radiance field. However, discrete 3D Gaussians usually produce poor depth with few geometry details but lots of floaters, which hinders the effective modeling of smooth radiance fields. To address this issue, we propose to learn a radiance field within a continuous view-dependent color field parameterized by neural networks. With continuous constraints in color, the bias on low-frequency signals of neural networks can highly encourage the geometry modeling to contribute to high-frequency color variations on images, getting rid of solely relying on the color attribute itself. Moreover, we impose a constraint to improve the Lipschitz continuity of the neural color field, making large changes of each Gaussian's color also match with large changes of its position in terms of a ratio. To this end, we additionally introduce novel self-learning strategies to improve the learning of the neural view-dependent color field without any external knowledge or priors, aiming for better generalization on unseen scenes. Our numerical and visual comparisons on widely used benchmarks justify our idea and show better ability of high fidelity geometry recovery in 3DGS. Project page: https://github.com/yangyixi21/Neural-Color-Fields-3DGS.
