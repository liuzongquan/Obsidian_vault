---
title: "3D Neural Rendering for Automated Ultrasonic Laser Scans"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00527"
tags: ["complex-nerfacto", "超声激光扫描", "神经渲染"]
---

# 3D Neural Rendering for Automated Ultrasonic Laser Scans

论文用机械臂带动激光测振扫描并结合复数NeRF重建三维表面波场，保留视角ZNCC达0.60，基线RGB方法仅0.28。

[阅读原文](https://arxiv.org/abs/2611.00527)

## 内容

arXiv:2611.00527v1 Announce Type: new
Abstract: Laser doppler vibrometer (LDV) scans can be used to detect defects and cracks in manufactured parts before they are deployed. This work presents a method for reconstructing the steady-state surface wavefield of a three-dimensional part by combining automated robotic manipulation with neural rendering. A six-degree-of-freedom (6-DOF) robotic manipulator (UFactory xArm6) with an embedded piezoelectric transducer presented an acoustically excited test article to a stationary LDV at a sequence of known orientations, yielding a set of complex-valued 2D scans with poses derived analytically from the arm kinematics rather than from image-based pose estimation. These scans were used to train a novel complex-nerfacto model, a modified Neural Radiance Field (NeRF) pipeline that replaces the standard three-channel RGB output head with a two-channel output. Complex-nerfacto represents the real and imaginary velocity components of a wavefield, preserving the complex measurement without quantization. Reconstructions of a welded aluminum cylinder and a welded T-bracket were evaluated against measured scans using Z-normalized cross-correlation (ZNCC). The complex-valued pipeline achieved a mean ZNCC of 0.60 at held-out viewing angles, compared with 0.28 for a baseline RGB nerfacto model trained on rendered images of the same data. The resulting surface wavefield reconstructions supported defect detection and characterization on complex components. We identify geometry reconstruction from sparse LDV scans as the remaining obstacle to practical deployment.
