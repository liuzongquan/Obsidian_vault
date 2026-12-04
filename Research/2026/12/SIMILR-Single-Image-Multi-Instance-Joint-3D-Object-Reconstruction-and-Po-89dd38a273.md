---
title: "SIMILR: Single-Image Multi-Instance Joint 3D Object Reconstruction and Pose Estimation Leveraging Recurrence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.14389"
tags: ["SIMILR", "高斯泼溅", "6D位姿估计"]
---

# SIMILR: Single-Image Multi-Instance Joint 3D Object Reconstruction and Pose Estimation Leveraging Recurrence

提出SIMILR反向使用高斯泼溅，从单图多实例的隐式多视角联合重建物体并估计各实例6D位姿，在合成与真实料箱抓取场景验证未知物体重建与位姿精度。

[阅读原文](https://arxiv.org/abs/2606.14389)

## 内容

arXiv:2606.14389v2 Announce Type: replace
Abstract: Joint 3D object reconstruction and 6D object pose estimation from a single image is an inherently ill-posed problem. In industrial settings, however, multiple instances of an object are often randomly arranged in bins, implicitly providing several views of the same object within a single image. We leverage this implicit multi-view geometry to jointly reconstruct the object in 3D and estimate the 6D pose of each visible object instance. To this end, we present SIMILR, a new Gaussian-Splatting-based approach that inverts the original Gaussian Splatting formulation: instead of rendering a single scene from multiple cameras, we render multiple object instances from a single camera. Our method relies on an instance segmentation and subsequent Structure from Motion initialization. In contrast to learned monocular depth estimation, we perform true geometry-based reconstruction from image evidence, mitigating hallucinations caused by training data priors, which is crucial in industrial applications that require reliable and verifiable geometric measurements. We evaluate SIMILR on synthetic and real bin-picking scenarios, and demonstrate accurate reconstruction of previously unseen objects as well as reliable pose estimation of individual instances.
