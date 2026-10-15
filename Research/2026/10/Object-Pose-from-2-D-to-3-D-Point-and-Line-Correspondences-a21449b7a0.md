---
title: "Object Pose from 2-D to 3-D Point and Line Correspondences"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19734"
tags: ["物体位姿", "点线对应", "对偶四元数"]
---

# Object Pose from 2-D to 3-D Point and Line Correspondences

提出基于对偶四元数的点线对应物体位姿估计，用信赖域优化对噪声和误匹配鲁棒。

[阅读原文](https://arxiv.org/abs/2610.19734)

## 内容

arXiv:2610.19734v1 Announce Type: new
Abstract: In this paper we present a method for optimally estimating the rotation and translation between a camera and a 3-D object from point and/or line correspondences. First we devise an error function and second we show how to minimize this error function. The quadratic nature of this function is made possible by representing rotation and translation with a dual number quaternion. We provide a detailed account of the computational aspects of a trust-region optimization method. This method compares favourably with Newton's method which has extensively been used to solve the problem at hand, with Faugeras-Toscani linear method [6] for calibrating a camera, and with the Levenberg-Marquardt non-linear optimization method. Finally we present some experimental results which demonstrate the robustness of our method with respect to image noise and matching errors.
