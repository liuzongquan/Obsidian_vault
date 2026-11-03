---
title: "4D Triangle Splatting Reconstruction of Dynamic Endoscopic Scenes from Monocular Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02034"
tags: ["SurgicalTS", "4D重建", "内窥镜"]
---

# 4D Triangle Splatting Reconstruction of Dynamic Endoscopic Scenes from Monocular Videos

提出自监督三角溅射框架，用四元数形变建模单目内窥镜动态场景，超越现有方法并降低训练时间。

[阅读原文](https://arxiv.org/abs/2611.02034)

## 内容

arXiv:2611.02034v1 Announce Type: new
Abstract: Robust 4D reconstruction of deformable endoscopic scenes from monocular videos remains challenging due to non-rigid tissue deformation, illumination changes, occlusions, and unknown camera trajectories. Reliable dynamic reconstruction of endoscopies could significantly enhance visualization, diagnostic accuracy and intraoperative guidance of minimally invasive procedures. We propose SurgicalTS, a self-supervised triangle-splatting framework for dynamic endoscopic scene reconstruction from static monocular cameras. The scene is represented by a canonical set of triangles jointly optimized with a deformation network. We introduce a quaternion-based deformation model, an improved color parametrization, spatio-temporal priors, and a redefined initialization strategy that improves completeness under occlusions. Extensive evaluation on challenging in-vivo endoscopy videos from diverse procedures shows that SurgicalTS successfully models soft-tissue deformations and tool-tissue interactions over time, while consistently outperforming state-of-the-art methods. Our method also reduces training times while maintaining competitive geometric and photometric accuracy results, highlighting the effectiveness of quaternion-based deformation modelling with physical consistency for robust and efficient 4D reconstruction of endoscopic scenes.
