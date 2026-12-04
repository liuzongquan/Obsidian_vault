---
title: "A Deep Learning Benchmark of Geometric Crack-Width Estimators for Concrete Inspection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05555"
tags: ["裂缝宽度估计", "混凝土检测", "基准"]
---

# A Deep Learning Benchmark of Geometric Crack-Width Estimators for Concrete Inspection

构建混凝土裂缝分类、分割与物理宽度估计的深度学习基准，面积长度法误差最低1.41mm。

[阅读原文](https://arxiv.org/abs/2612.05555)

## 内容

arXiv:2612.05555v1 Announce Type: new
Abstract: Automated crack inspection can reduce the time, subjectivity and labour associated with assessing concrete infrastructure; however, many existing approaches identify or segment cracks without converting their predictions into measurements that support engineering decisions. This study presents an integrated computer vision framework for crack classifica- tion, pixel-level segmentation, and physical width estimation, designed for computationally constrained robotic inspection systems. We evaluated three state-of-the-art lightweight image classifiers on 1,385 crack and non-crack images and selected YOLO26n-cls based on its balance of predictive performance, model size, and computational efficiency. A U- Net trained on 998 annotated images then generated binary crack masks for geometric analysis. Four width estimation methods (area-to-length estimation, skeletonisation with the Euclidean distance transform, rotating line measurement and tangent-normal orthogonal measurement) were compared using 75 manually measured reference points from 15 crack images. Area-to-length had the lowest mean absolute error (1.41 mm) and root-mean-square error (1.89 mm). The distance transform was the best local estimator (2.10 mm) and had the lowest relative error. The complete pipeline was implemented in a Python interface that visualises crack predictions, segmentation masks, measurement locations and estimated widths. These results demonstrate the potential of combining lightweight deep learning with interpretable geometric analysis to support accessible and automated structural inspection
