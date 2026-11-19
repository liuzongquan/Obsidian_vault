---
title: "MANGO-Grasp: Mahalanobis Fields over Geometry-Oriented 3D Gaussians for Cross-Embodiment Dexterous Grasping"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.02014"
tags: ["MANGO-Grasp", "灵巧抓取", "3D高斯"]
---

# MANGO-Grasp: Mahalanobis Fields over Geometry-Oriented 3D Gaussians for Cross-Embodiment Dexterous Grasping

提出MANGO-Grasp各向异性交互框架，用几何导向3D高斯与马氏场实现跨具身灵巧抓取，真实实验成功率86%。

[阅读原文](https://arxiv.org/abs/2608.02014)

## 内容

arXiv:2608.02014v3 Announce Type: replace-cross
Abstract: Cross-embodiment dexterous grasping aims to synthesize stable grasps across heterogeneous multi-fingered hands with little or no embodiment-specific tuning. Existing interaction-centric methods achieve promising results, but their object representations often underrepresent local surface geometry, hand descriptors do not explicitly capture both morphology and kinematics, and hand-object interaction modeling is typically isotropic. We propose MANGO-Grasp, an anisotropic interaction framework that represents objects as geometry-oriented 3D Gaussian primitives to better preserve local surface geometry, and encodes hands into pretrained descriptors that capture both morphology and kinematics. Hand-object interaction is modeled using anisotropic Mahalanobis fields that reflect the directional nature of contact and guide a shared optimization for grasp realization across embodiments. On the CMAP and MultiGripperGrasp benchmarks, MANGO-Grasp outperforms the strongest seen-hand baseline by up to 8.24 percentage points in simulation. It also transfers zero-shot to the unseen SharpaWave hand, improving over the strongest zero-shot baseline by up to 16.57 percentage points, and achieves 86% success in real-world experiments. The code and additional materials are available at https://connor-zh.github.io/MANGO-Grasp/.
