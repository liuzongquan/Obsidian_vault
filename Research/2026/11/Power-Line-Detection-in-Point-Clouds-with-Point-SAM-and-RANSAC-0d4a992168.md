---
title: "Power Line Detection in Point Clouds with Point-SAM and RANSAC"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21438"
tags: ["电力线检测", "Point-SAM", "点云"]
---

# Power Line Detection in Point Clouds with Point-SAM and RANSAC

比较规则与迁移学习分割及RANSAC悬链线拟合，在自建PowLiDFR点云数据集上无监督迁移优于规则方法。

[阅读原文](https://arxiv.org/abs/2611.21438)

## 内容

arXiv:2611.21438v1 Announce Type: new
Abstract: This article deals with the problem of detecting the position of power lines in airborne laser scanning point clouds. We address both the problem of segmenting power lines from background like ground and vegetation and of identifying individual lines. For segmentation we compare a rule-based approach with one based on transfer learning (Point-SAM). For individual line detection, we derive the mathematical formulas for RANSAC applied to 3D catenaries and compare it with a non-parametric method (TriplClust). All methods are evaluated on a newly created dataset "PowLiDFR", which we make publicly available. The samples have been taken from the French project LiDAR HD and cover a variety of terrain layouts and point cloud resolutions. On this dataset, an unsupervised transfer learning outperformed a mere rule-based segmentation, and for individual power line detection, RANSAC was better in following the shape of catenaries than the non-parametric algorithm.
