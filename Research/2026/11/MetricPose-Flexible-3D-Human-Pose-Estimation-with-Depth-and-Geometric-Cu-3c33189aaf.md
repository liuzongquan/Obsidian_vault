---
title: "MetricPose: Flexible 3D Human Pose Estimation with Depth and Geometric Cues"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08954"
tags: ["MetricPose", "3D姿态估计", "度量深度"]
---

# MetricPose: Flexible 3D Human Pose Estimation with Depth and Geometric Cues

MetricPose在全身姿态估计器中加入可选度量深度与几何模块，RGB-D下相机局部关节点误差降54.61%。

[阅读原文](https://arxiv.org/abs/2611.08954)

## 内容

arXiv:2611.08954v1 Announce Type: new
Abstract: In this paper, we present a 3D human pose estimator that predicts metrically accurate human joint positions in the camera coordinate frame. This task requires recovering the configuration of the body joints, scale, and metric camera-local placement. In monocular images, body size and camera distance are coupled through perspective projection and therefore cannot be determined uniquely from image alone. This ambiguity can be reduced by combining three complementary sources of information: learned RGB priors, direct depth measurements, and geometric constraints (e.g., ground contact) from the environment. We extend a pretrained full-body estimator with optional metric depth and geometry-processing modules that improve camera-distance estimation and depth-guided body refinement while preserving RGB-only operation. The resulting unified model supports RGB, RGB-Ground, and RGB-D using shared learned parameters. Unlike pelvis-relative error, camera-local error also measures placement relative to the camera. Compared with the existing foundation model SAM 3D Body, our methods with RGB, RGB-Ground, and RGB-D modes reduce camera-local joint-position error by 12.16%, 31.00% and 54.61% respectively.
