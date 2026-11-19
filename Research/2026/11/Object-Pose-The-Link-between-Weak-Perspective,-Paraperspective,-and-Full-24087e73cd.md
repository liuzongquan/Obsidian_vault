---
title: "Object Pose: The Link between Weak Perspective, Paraperspective, and Full Perspective"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 64
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24095"
tags: ["位姿估计", "弱透视", "几何"]
---

# Object Pose: The Link between Weak Perspective, Paraperspective, and Full Perspective

给出DeMenthon-Davis位姿法的代数推导，并分析弱透视与准透视迭代方法的收敛性。

[阅读原文](https://arxiv.org/abs/2611.24095)

## 内容

arXiv:2611.24095v1 Announce Type: new
Abstract: Recently, DeMenthon and Davis [4,5] proposed a method for determining the pose of a 3-D object with respect to a camera from 3-D to 2-D point correspondences. The method consists of iteratively improving the pose computed with a weak perspective camera model to converge, at the limit, to a pose estimation computed with a perspective camera model. In this paper we give an algebraic derivation of DeMenthon and Davis' method and we show that it belongs to a larger class of methods where the perspective camera model is approximated either at zero order (weak perspective) or first order (paraperspective). We describe in detail an iterative paraperspective pose computation method for both non coplanar and coplanar object points. We analyse the convergence of these methods and we conclude that the iterative paraperspective method (proposed in this paper) has better convergence properties than the iterative weak perspective method. We introduce a simple way of taking into account the orthogonality constraint associated with the rotation matrix. We analyse the sensitivity to camera calibration errors and we define the optimal experimental setup with respect to imprecise camera calibration. We compare the results obtained with this method and with a non-linear optimization method.
