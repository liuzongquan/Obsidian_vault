---
title: "Points, Not Pixels: Keypoints, Masks and Oblique Geometry for Floating-Roof Tank Fill Estimation from Overhead Imagery"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27624"
tags: ["SynTank-25k", "关键点回归", "储罐液位"]
---

# Points, Not Pixels: Keypoints, Masks and Oblique Geometry for Floating-Roof Tank Fill Estimation from Overhead Imagery

用亚像素关键点与斜视几何反演估算浮顶罐液位，并发布24987张物理渲染的SynTank-25k数据集，误差较分割基线降低22%。

[阅读原文](https://arxiv.org/abs/2611.27624)

## 内容

arXiv:2611.27624v1 Announce Type: new
Abstract: The floating roof of an oil storage tank rests on the stored liquid, so its depth below the rim measures how full the tank is. In optical overhead imagery, this depth appears only as the crescent shadow the rim casts on the roof, often a few pixels wide. Thin shadows are difficult to measure at overhead-image resolution, and nadir-based height conversions introduce errors in oblique views. Under a local affine camera, roof depth determines the rim-to-shadow displacement through the sun and camera geometry. We regress the boundaries as sub-pixel keypoints and invert this relation with a closed-form estimator that models oblique views. Available public tank datasets do not label roof position, so we introduce SynTank-25k, 24,987 physically based renders with exact roof, shadow and camera geometry. Using the oblique estimator, the keypoint pipeline reduces fill error by $22\%$ relative to the segmentation baseline on SynTank-25k. On shadows narrower than $6\text{ px}$, its error is also lower than that obtained by converting true binary masks. Our oblique estimator reduces the error of the nadir formula elevenfold at the steepest views. On 6,558 real NAIP tank crops defined by bounding boxes, about half of the fill estimates pass internal consistency checks; NAIP has no fill labels. Data and code will be released.
