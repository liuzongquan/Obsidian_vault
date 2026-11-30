---
title: "Points2Medial: Feed-Forward Medial Fields from Point Clouds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36442"
tags: ["Points2Medial", "中轴场", "点云"]
---

# Points2Medial: Feed-Forward Medial Fields from Point Clouds

Points2Medial从稀疏有向点云前馈预测连续SDF与中轴场，无需逐形状拟合并降低中轴距离误差。

[阅读原文](https://arxiv.org/abs/2611.36442)

## 内容

arXiv:2611.36442v1 Announce Type: new
Abstract: The medial axis transform describes a solid through its internal skeleton and associated radii, providing a compact representation for shape analysis, reconstruction, and geometric modeling. Neural medial fields make this information accessible through continuous functions, but existing approaches require fitting a separate network to each shape. We introduce Points2Medial, a feed-forward model that predicts continuous signed distance and medial fields from sparse oriented point clouds, generalizing to unseen shapes without test-time network fitting. Learning this mapping across shapes requires reasoning beyond local surface geometry: similar patches can belong to shapes with very different thicknesses. Our key idea is to associate interior queries with estimated surface points, or anchors. At each anchor, the model combines local geometry with global shape context to predict the radius of a maximal inscribed sphere tangent to the surface at that point. Training uses geometric constraints without requiring ground-truth medial axes or radii. The predicted fields jointly define an implicit medial axis from which a medial mesh can be extracted. Points2Medial achieves lower mean medial-axis Chamfer and Hausdorff distances on ABC than those reported for Q-MDF, and comparable accuracy on Thingi10K despite being trained only on ABC. As a by-product, our SDF branch reduces mean signed-distance error deep inside ABC shapes by a factor of 6--8 compared with Points2Surf.
