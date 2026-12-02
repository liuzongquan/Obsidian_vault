---
title: "PelviSDF: Pelvic Bone Signed Distance Fields from CT for Real-Time Haptics and Surgical Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02386"
tags: ["PelviSDF", "有符号距离场", "手术规划"]
---

# PelviSDF: Pelvic Bone Signed Distance Fields from CT for Real-Time Haptics and Surgical Planning

提出从盆腔CT预测骶骨与髋骨稠密有符号距离场的PelviSDF，支持实时力反馈与手术路径搜索。

[阅读原文](https://arxiv.org/abs/2612.02386)

## 内容

arXiv:2612.02386v1 Announce Type: new
Abstract: Purpose: Pelvic CT segmentation models output voxel masks, whereas haptic simulation and surgical planning need distance and surface-normal queries at arbitrary points. We present PelviSDF, a network predicting dense signed distance fields (SDFs) for the sacrum and hip bones from pelvic CT. Methods: A VISTA3D segmentation locates each bone. A trainable U-Net decoder on a fine-tuned, then frozen, VISTA3D SegResNet encoder then predicts the field inside that region. Training and evaluation use the CTPelvic1K CLINIC subset (103 cases, 72/20/11 split). The Euclidean distance transform (EDT) of the same segmentation gives the VISTA3D+EDT baseline, so both methods start from one localization. Results: Reconstruction Dice reaches 0.958, 0.985, and 0.987 for the sacrum, right hip, and left hip, against 0.928, 0.957, and 0.957 for VISTA3D+EDT. Across the test patients, PelviSDF deviates from exact mesh search by 0.158 N (mean force) and 5.3 degrees (mean angle). A query takes 1.2 $\mu$s, against 4,987 $\mu$s for exact mesh search and 25.7 $\mu$s for the same search through a bounding-volume hierarchy (BVH). VISTA3D+EDT gives a similar force deviation but 17.8 degrees of angular deviation. In an iliosacral (IS) screw corridor search over 22 sides, both fields find 7 of 13 feasible corridors, and only VISTA3D+EDT accepts infeasible ones. Conclusion: One predicted field serves surface reconstruction, haptic force rendering, and geometric surgical planning.
