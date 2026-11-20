---
title: "MorphTwin: Enriching Deformable Material Responses from Videos for Morphable and Interactive Physical Twins"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.25963"
tags: ["MorphTwin", "可形变材质", "物理孪生"]
---

# MorphTwin: Enriching Deformable Material Responses from Videos for Morphable and Interactive Physical Twins

提出MorphTwin丰富局部形变模式并校准刚度映射，泊松比误差较PhysTwin降低75.8%。

[阅读原文](https://arxiv.org/abs/2611.25963)

## 内容

arXiv:2611.25963v1 Announce Type: new
Abstract: Reconstructing interactive physical twins from video requires accurately capturing how objects deform while maintaining efficient simulation. We observe that reproducing motion in a video does not guarantee correct responses to new forces when the physical representation restricts how an object can deform. In spring-based twins, coupling between volume and shape responses creates such a limitation. We present MorphTwin, which enriches local deformation modes to capture and independently control these responses while retaining standard spring forces and explicit simulation. To support interpretable material editing and transfer, we use offline calibration to map shared relative response changes to stiffness updates on each reconstructed graph. Under identical inverse settings on synthetic scenes, MorphTwin reduces the mean absolute error of Poisson's ratio by 75.8% and the mean relative error of Young's modulus by 22.1% compared to PhysTwin. We introduce an egocentric stereo and RGB-D benchmark covering interactions with objects of varying stiffness. Real-world experiments demonstrate improved reconstruction accuracy and up to 14.4% lower future tracking error than PhysTwin at interactive speeds.
