---
title: "Zero-Shot Grasping from Local Surface Geometry"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39951"
tags: ["RCVGrasp", "零样本抓取", "局部几何"]
---

# Zero-Shot Grasping from Local Surface Geometry

提出RCVGrasp，仅用局部表面几何做零样本抓取预测，并开源数据与实现。

[阅读原文](https://arxiv.org/abs/2611.39951)

## 内容

arXiv:2611.39951v1 Announce Type: new
Abstract: Robotic grasping of novel objects remains challenging, especially in unstructured environments without object models or prior knowledge. Many learning-based methods rely on global representations or large datasets, limiting generalization. We present RCVGrasp, a zero-shot grasp-prediction framework that operates solely on local surface geometry. A parallel-jaw grasp is represented as a pair of 3D surface patches corresponding to gripper contacts, and grasp feasibility is formulated as a binary classification over patch pairs. Our network is trained entirely on procedurally generated synthetic data using geometric constraints, without object meshes, CAD models, or RGB information. The model learns to identify graspable contact configurations directly from point cloud geometry. Experiments demonstrate high accuracy on synthetic data, effective transfer to standard object benchmarks, and reliable real-world grasping of unseen objects. These results highlight the power of local geometry-driven representations for zero-shot, transferable grasp prediction. The dataset and implementation are publicly available at https://github.com/JJayaL/RCVGrasp.
