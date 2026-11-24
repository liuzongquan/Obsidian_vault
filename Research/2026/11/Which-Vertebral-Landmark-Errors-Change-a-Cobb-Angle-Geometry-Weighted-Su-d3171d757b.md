---
title: "Which Vertebral Landmark Errors Change a Cobb Angle? Geometry-Weighted Supervision for Radiographic Landmark Regression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28156"
tags: ["Cobb角", "椎体关键点", "几何加权监督"]
---

# Which Vertebral Landmark Errors Change a Cobb Angle? Geometry-Weighted Supervision for Radiographic Landmark Regression

从三角度读片几何推导加权损失监督椎体角点，对称百分比误差由18.45%降至16.89%。

[阅读原文](https://arxiv.org/abs/2611.28156)

## 内容

arXiv:2611.28156v1 Announce Type: cross
Abstract: A network that localizes vertebral corners can reduce pixel error while rotating the line used to measure spinal curvature. We derive a training loss from the geometry of a three-angle reader. Of the eight corner-displacement degrees of freedom of a vertebral quadrilateral, one local direction rotates its left-to-right chord. The angular sensitivity in this direction is inversely proportional to chord width. An orthonormal Hadamard basis lets us give this residual extra weight during training while retaining supervision on the other seven directions. In five-fold image-level development experiments on 372 anteroposterior radiographs, we compared three objectives across 45 fits of the same landmark network. The three-seed corner ensemble reduced pooled symmetric percentage error from 18.45% with coordinate supervision to 17.20% with geometry weighting. Adding a soft pairwise-angle term yielded 16.89%, a paired difference of $-1.56$ percentage points from coordinate supervision (95% image-bootstrap interval $[-2.51,-0.61]$). The interval for the increment from adding the soft term included zero. In a single-fold comparison, direct unit-chord supervision also reduced error, and its difference from geometry weighting was uncertain. Across single-seed runs, rotational residual error fell by 36.1% while normalized corner error rose from 2.60% to 2.71%. Perturbing one vertebra at a time also showed when a small rotation changes the selected end pair. These results identify a measurable trade-off between landmark fidelity and agreement with a specified geometric reader. The evaluation concerns an internal image-level split and landmark-derived target angles.
