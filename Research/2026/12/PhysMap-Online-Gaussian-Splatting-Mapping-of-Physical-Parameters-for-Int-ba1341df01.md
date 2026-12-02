---
title: "PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01495"
tags: ["PhysMap", "物理参数", "高斯SLAM"]
---

# PhysMap: Online Gaussian Splatting Mapping of Physical Parameters for Interactive Scenes

提出在线高斯泼溅SLAM系统PhysMap，用DINOv3特征估计物体密度、杨氏模量与泊松比，并用高斯过程选择下一个测量物体。

[阅读原文](https://arxiv.org/abs/2612.01495)

## 内容

arXiv:2612.01495v1 Announce Type: new
Abstract: Online 3D maps capture the geometry of a scene and answer language queries about its objects, but they do not tell how the objects respond when pushed or pressed. Existing estimators of physical parameters work offline on one finished object at a time and from appearance alone. We present PhysMap, an online Gaussian splatting SLAM system that estimates the density, Young's modulus, and Poisson's ratio of every object from the DINOv3 features that also answer open-vocabulary queries. Each appearance estimate carries a standard deviation and is fused with a prior for the recognized object category, which keeps it reliable under blur and partial views. A value measured by interaction is treated as an observation of the map like a camera frame and propagated to similar objects by a Gaussian process that also selects the next object to measure. On Replica and ScanNet, our system reduces the density error of appearance-based methods by more than half and the stiffness error by at least 20\% in under 2\,s per scene against 26\,s to 70\,min for the others, while keeping the tracking accuracy of the underlying SLAM at up to 15 FPS. It also gives the lowest mass error on ABO-500 and on real captures of weighed objects, and its parameters drive the simulation of a mapped real room. Measuring three objects per scene chosen by the Gaussian process lowers the density and stiffness errors of the others by over 25\%. Code is available at https://github.com/Lab-of-AI-and-Robotics/PhysMap.
